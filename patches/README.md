# Zephyr tree patches

Patches that must be applied to `zephyr/` for this board to work fully. They
cannot live in a board root, because a board root only contributes `boards/` —
it cannot override driver sources.

Apply from the workspace `zephyr/` directory:

```bash
cd <workspace>/zephyr
git apply ../board-uedx32480035e-wb-a/patches/*.patch
```

Check first whether they are already applied — the pinned zephyr revision in
`west.yml` (`31b272f0e43`) **already contains them as working-tree changes**, so
a fresh `git apply` there will fail with "patch does not apply". That failure
means the patch is already in place, not that something is wrong:

```bash
git -C zephyr diff --stat drivers/sdhc/sdhc_esp32.c   # non-empty => applied
```

They only need reapplying after the zephyr checkout is moved or reset.

---

## 0001-drivers-sdhc-esp32-add-DMA-bounce-buffer.patch

**Without this, every file read from the SD card fails with `-EINVAL` (-22),
while directory listing appears to work.**

The ESP32-S3 SDMMC peripheral has an internal DMA engine that can only reach
internal SRAM — the range `0x3FC88000`–`0x3FD00000` on this SoC
(`SOC_DMA_LOW`/`SOC_DMA_HIGH` in `soc/esp32s3/include/soc/soc.h`).
`sdhc_esp32.c` enforces this in `sdmmc_host_do_transaction()`:

```c
if ((((intptr_t)cmdinfo->data % 4) != 0) || !esp_ptr_dma_capable(cmdinfo->data)) {
        ret = ESP_ERR_INVALID_ARG;   /* -> -EINVAL */
        goto out;
}
```

Zephyr's SD subsystem (`subsys/sd/sd_ops.c`, `card_read_blocks()`) has a bounce
buffer, but it only triggers on **misalignment** — it checks
`CONFIG_SDHC_BUFFER_ALIGNMENT`, not DMA reachability. A buffer that is 4-byte
aligned but sits outside the DMA window passes that check, goes straight to
`card_read()`, and is then rejected by the driver.

Directory listing survives because those paths use the SD subsystem's own
`card->card_buffer`, which lands in `.bss` inside the DMA window. File reads
hand down a FatFs buffer that does not.

The patch adds a 4 KB word-aligned static bounce buffer in the driver and routes
non-DMA-capable transfers through it — copy in before writes, copy out after
reads. Transfers larger than 4 KB that are also non-DMA-capable are still
rejected, with an explicit error rather than a bare `-EINVAL`.

Upstream status: not submitted.
