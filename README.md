# board-uedx32480035e-wb-a

Zephyr board support for the **VIEWE UEDX32480035E-WB-A**, in its own repository
so it is versioned independently of the Zephyr tree.

This repo is the **west manifest repository** — topology **T2** (star, with the
board/application repo at the centre rather than zephyr). See *Workspace* below.

One caveat to the "nothing here modifies `zephyr/`" ideal: SD card reads need a
driver patch that cannot live in a board root. It is shipped under
[`patches/`](patches/README.md) — see *SD card* below.

---

## VIEWE UEDX32480035E-WB-A

![UEDX32480035E-WB-A](boards/viewe/uedx32480035e_wb_a/doc/img/uedx32480035e_wb_a.webp)

An ESP32-S3 smart display module: 3.5" 320x480 IPS TFT with capacitive touch,
16 MB flash, 8 MB Octal PSRAM, microSD, WS2812 RGB LED, buzzer, I2S audio pads,
and Wi-Fi / Bluetooth LE.

Manufacturer: [VIEWE](https://viewedisplay.com/). The photo above is of the 2.8"
sibling — the two boards share one PCB (and one schematic, *UEDX24320028E-WB-A
V1.1*); only the display module differs.

### Build targets

| Target | Purpose |
|---|---|
| `uedx32480035e_wb_a/esp32s3/procpu` | Main application core. All peripherals. |
| `uedx32480035e_wb_a/esp32s3/appcpu` | AMP helper core. **No peripherals described.** |

Building a normal application against `appcpu` fails on missing devicetree
nodes. That is expected, not a bug — the target exists only to produce a helper
image for asymmetric multiprocessing.

### Design notes

Three things are worth knowing before reading the DTS, because each contradicts
what the vendor's own material says:

- **The display controller is an ST7796S, not an ST7789.** The panel is labelled
  *ST7365P* by the vendor, and their Arduino header sets
  `ESP_PANEL_BOARD_LCD_CONTROLLER ST7789`. Both are wrong. The register map —
  `CSCON` (0xF0) unlocked with 0xC3/0x96, then 0xB4/0xC0/0xC5/0xE0/0xE1/0xE8 —
  is Sitronix ST7796S. Zephyr's in-tree `sitronix,st7796s` driver drives it, so
  no custom driver is needed. Init values come from the vendor's
  `BOARD_VIEWE_UEDX32480035E_WB_A.h`.
- **Touch is `chipsemi,chsc6540`, not `chsc6x`.** The `chsc6x` variant reads a
  5-byte packet with 8-bit coordinates (max 255) and would wrap on a 480 px
  axis. `chsc6540` is the 7-byte, 12-bit big-endian protocol. Neither binding
  supports `reset-gpios`.
- **The SD data lines were traced from the schematic.** The vendor README labels
  them MOSI/MISO, which is misleading for a 4-bit SDIO bus.

Two mechanical details that bite when editing the DTS:

- **GPIO bank indices are not IO numbers above 31.** `gpio0` covers IO0–IO31 at
  index 0–31; `gpio1` covers IO32–IO53 at index **0–21**. So IO47 is
  `<&gpio1 15>` — subtract 32.
- **IO47/IO48 are the panel's IM0/IM1 interface-mode straps**, held high via
  `gpio-hog`. That is why `Kconfig.defconfig` forces `CONFIG_GPIO_HOGS=y`
  whenever `DISPLAY` is on.

Free GPIOs: IO5–IO12, IO33–IO37. IO26–IO32 are consumed by the module's Octal
PSRAM; IO0/IO2/IO3/IO45/IO46 are strapping pins.

Full pin assignments are in
[`boards/viewe/uedx32480035e_wb_a/doc/index.rst`](boards/viewe/uedx32480035e_wb_a/doc/index.rst).

---

## Using it

The board is found automatically — no `BOARD_ROOT`, no `ZEPHYR_EXTRA_MODULES`:

```bash
cd <workspace>            # the west topdir, e.g. ~/zephyrproject
source .venv/bin/activate
west build -p always -b uedx32480035e_wb_a/esp32s3/procpu zephyr/samples/hello_world
west flash
west espressif monitor
```

Verify discovery with `west boards | grep uedx`.

Use `-p always` whenever devicetree or Kconfig changes — a stale CMake cache
silently keeps the old devicetree output.

### Workspace

Topology **T2**: this repository is the manifest repo and zephyr is a project
beneath it.

```
<workspace>/                        west topdir
├── .west/config                    manifest.path = board-uedx32480035e-wb-a
├── board-uedx32480035e-wb-a/       this repo — manifest repo AND board root
│   ├── west.yml                    pulls in zephyr + its modules
│   ├── zephyr/module.yml           board_root: .
│   └── patches/                    zephyr tree patches (see SD card)
├── zephyr/                         project
├── modules/                        projects (via zephyr's manifest import)
├── bootloader/
└── tools/
```

Two things combine to make the zero-configuration build work: `west.yml` makes
west aware of this repo, and `zephyr/module.yml` with `board_root: .` makes
Zephyr's build system scan `boards/` here.

To create such a workspace from scratch:

```bash
west init -m <url-of-this-repo> --mf west.yml <workspace>
cd <workspace> && west update
# then apply patches/ -- see below
```

### Updating

**`west update` needs care in an existing workspace.** `west.yml` pins zephyr to
a specific SHA that is a *local* commit — not present on the GitHub remote — so
`west update` cannot fetch it and will fail. If the pin is changed to an upstream
tag, update will move the zephyr checkout, which both disturbs local work there
and drops the SD card patch.

Before running it, check what the zephyr tree holds:

```bash
git -C zephyr status
git -C zephyr log --oneline -5
```

west also expects a `manifest-rev` ref in each project. If zephyr was previously
the manifest repo (topology T1) it will not have one, and manifest resolution
fails with *"Not a valid object name refs/heads/manifest-rev"*. Create it
without touching any files:

```bash
git -C zephyr update-ref refs/heads/manifest-rev HEAD
```

### Console

USB-CDC on `/dev/ttyACM0`, via the ESP32-S3's **native USB-Serial-JTAG**
peripheral on IO19/IO20 (`zephyr,console = &usb_serial`). There is no
UART-to-USB adapter on this board.

Note that Zephyr's `printk`/logging output does not always appear on this
transport after boot. The ESP ROM function `ets_printf` writes to the same
device and is a reliable fallback when debugging early or high-rate paths.

### SD card

**SD card reads require [`patches/0001-drivers-sdhc-esp32-add-DMA-bounce-buffer.patch`](patches/).**
Without it, mounting and directory listing appear to work while *every file read
fails with `-EINVAL` (-22)*.

The ESP32-S3 SDMMC DMA engine can only reach internal SRAM
(`0x3FC88000`–`0x3FD00000`), and `sdhc_esp32.c` rejects any buffer outside it.
Zephyr's SD subsystem has a bounce buffer, but it triggers only on
*misalignment*, not on DMA reachability — so a correctly aligned FatFs buffer
outside the window sails through the subsystem check and is refused by the
driver. Directory listing survives only because those paths happen to use the
subsystem's own `card_buffer`, which lands in `.bss` inside the window.

See [`patches/README.md`](patches/README.md) for the full analysis and how to
tell whether it is already applied.

---

## Status

**Hardware-verified** on the 3.5" board: display (ST7796S over MIPI-DBI SPI,
with and without SPI DMA), capacitive touch, microSD via FatFs (with the patch
above), WS2812 RGB LED, buzzer, and BLE — including pairing a BLE-HID gamepad
and receiving input reports.

**Not implemented:** I2S audio. The pads are wired for a MAX98357A
(BCLK=IO5, LRCLK=IO6, DIN=IO7) and the pins are documented, but no audio
support is described in the devicetree yet.

**Not exercised:** the `appcpu` target beyond confirming it configures; Wi-Fi.

### Performance notes

Measured on this panel, for anyone budgeting frame rates:

| Case | Rate |
|---|---|
| Full-screen 480x320 refresh | ~16 fps (SPI bandwidth bound) |
| 320x300 viewport, polled SPI | ~32 fps |
| 320x300 viewport, SPI DMA | ~41 fps |

Enabling SPI DMA needs `&dma { status = "okay"; }`, `dma-enabled` plus
`dmas`/`dma-names` on the SPI node, and `CONFIG_DMA=y`.

Two traps worth knowing:

- **PSRAM buffers passed to `display_write()` can render black** due to cache
  coherency when the buffer is written by a different thread than the one
  issuing the transfer. Use an internal-RAM strip buffer.
- **LVGL pointer-input transforms (`swap-xy`, `invert-x`, `invert-y`) only
  affect LVGL's own indev.** Code reading raw `INPUT_ABS_X`/`INPUT_ABS_Y` in an
  `INPUT_CALLBACK_DEFINE` callback sees untransformed values and must rotate
  them itself.

## Layout

```
west.yml                                west manifest (T2 topology)
zephyr/module.yml                       declares this repo as a Zephyr module (board_root)
boards/viewe/uedx32480035e_wb_a/        board definition (+ doc/, doc/img/)
patches/                                zephyr tree patches required by this board
```
