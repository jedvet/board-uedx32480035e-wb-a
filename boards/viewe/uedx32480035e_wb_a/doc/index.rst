.. zephyr:board:: uedx32480035e_wb_a

Overview
********

The VIEWE UEDX32480035E-WB-A is a 3.5" 320x480 IPS TFT display module with an
ESP32-S3 MCU and capacitive touch. It features Wi-Fi and Bluetooth Low Energy
connectivity, making it suitable for IoT applications with graphical user
interfaces.

It shares its PCB with the 2.8" ``uedx24320028e_wb_a`` sibling; only the display
module differs.

Key features include:

- ESP32-S3 dual-core Xtensa LX7 @ 240MHz
- 16MB Flash, 8MB PSRAM (Octal SPI)
- 3.5" IPS TFT display, 320x480, **Sitronix ST7796S** controller over MIPI-DBI SPI
- Capacitive touch panel (**CHSC6540** controller, I2C)
- microSD slot (4-bit SDIO)
- WS2812 RGB LED
- I2S audio output wired for a MAX98357A amplifier
- Buzzer
- USB-C for power and programming
- Boot and Reset buttons

For more information, see the `VIEWE website`_.

Hardware
********

Display controller
==================

**The panel is an ST7796S, despite the vendor labelling it ST7365P.** The
vendor's own Arduino board header sets
``ESP_PANEL_BOARD_LCD_CONTROLLER ST7789``, which is also wrong. The
initialisation register map is unambiguously Sitronix ST7796S: ``CSCON`` (0xF0)
unlocked with 0xC3/0x96, followed by 0xB4, 0xC0, 0xC5, 0xE0, 0xE1 and 0xE8.

Zephyr's in-tree ``sitronix,st7796s`` driver drives it; no custom driver is
needed. The init values in the board DTS come from the vendor's
``BOARD_VIEWE_UEDX32480035E_WB_A.h``.

Touch controller
================

The touch controller is ``chipsemi,chsc6540``, **not** ``chsc6x``. The
``chsc6x`` variant reads a 5-byte packet with 8-bit coordinates (max 255), which
would wrap on a 480 px axis. ``chsc6540`` is the 7-byte, 12-bit big-endian
protocol. Neither binding supports ``reset-gpios``.

Panel interface straps
======================

IO47 and IO48 are the panel's IM0/IM1 interface-mode select strapping pins. They
are held high with ``gpio-hog``, which is why ``Kconfig.defconfig`` forces
``CONFIG_GPIO_HOGS=y`` whenever ``DISPLAY`` is enabled.

Pin assignments
===============

Note that ``gpio0`` covers IO0–IO31 at DT index 0–31, while ``gpio1`` covers
IO32–IO53 at DT index **0–21** — so IO47 is ``<&gpio1 15>``. Always subtract 32
for IO numbers of 32 and above.

.. list-table::
   :header-rows: 1

   * - Function
     - Pins
   * - Display (MIPI-DBI SPI)
     - see ``uedx32480035e_wb_a-pinctrl.dtsi``
   * - Panel IM0 / IM1 straps
     - IO47 / IO48 (held high via ``gpio-hog``)
   * - microSD (4-bit SDIO)
     - CLK=IO14, CMD=IO17, D0=IO16, D1=IO18, D2=IO15, D3=IO21
   * - WS2812 RGB LED
     - IO0 (SPI3 MOSI only, ``line-idle-low``)
   * - I2S (MAX98357A)
     - BCLK=IO5, LRCLK=IO6, DIN=IO7
   * - Console (USB-CDC)
     - IO19 / IO20 (native USB-Serial-JTAG)

The vendor README labels the SD data lines MOSI/MISO, which is misleading; the
assignments above were traced from the schematic.

Free GPIOs: IO5–IO12 and IO33–IO37. IO26–IO32 are consumed by the module's Octal
PSRAM, and IO0/IO2/IO3/IO45/IO46 are strapping pins.

Supported Features
==================

.. zephyr:board-supported-hw::

Console
*******

``zephyr,console`` is assigned to ``&usb_serial`` — USB-CDC over the ESP32-S3's
native USB-Serial-JTAG peripheral on IO19/IO20, which appears as
``/dev/ttyACM0``. This is **not** a UART-to-USB adapter, and there is no
separate serial adapter on the board.

SD card support
***************

SD card reads require the ``sdhc_esp32`` DMA bounce-buffer patch shipped
alongside this board port. Without it, directory listing works but every file
read fails with ``-EINVAL``. See ``patches/README.md`` in this repository.

Programming and Debugging
*************************

.. zephyr:board-supported-runners::

Build and flash with the standard Espressif workflow:

.. code-block:: console

   west build -p always -b uedx32480035e_wb_a/esp32s3/procpu <application>
   west flash
   west espressif monitor

Use ``-p always`` whenever devicetree or Kconfig changes — a stale CMake cache
silently keeps the old devicetree output.

Board variants
==============

.. list-table::
   :header-rows: 1

   * - Target
     - Description
   * - ``uedx32480035e_wb_a/esp32s3/procpu``
     - Main application core. All peripherals live here.
   * - ``uedx32480035e_wb_a/esp32s3/appcpu``
     - AMP helper core. Has **no peripherals** described.

Building a normal application against the ``appcpu`` target fails on missing
devicetree nodes. That is expected: the target exists only to produce a helper
image for asymmetric multiprocessing.

References
**********

.. target-notes::

.. _`VIEWE website`: https://viewedisplay.com/
