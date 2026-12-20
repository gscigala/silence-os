# Hardware integration

Hardware intent is described in the root `README.md`: Raspberry Pi Zero WH, Wi-Fi, and HiFiBerry DAC+ Zero. The README suggests `raspberrypi0-wifi`, U-Boot, and SPI settings as local configuration examples; these are not committed or effective defaults.

## Audio

Product-specific audio integration is visible in:

- `sources/meta-silence/recipes-kernel/linux/linux-raspberrypi_%.bbappend`: adds `overlays/hifiberry-dac.dtbo` to `KERNEL_DEVICETREE`.
- `sources/meta-silence/recipes-bsp/bootfiles/rpi-config_%.bbappend`: adds `dtoverlay=hifiberry-dac` to deployed boot config.
- `sources/meta-silence/recipes-bsp/alsa-state/alsa-state.bbappend`: installs the project `alsa-base.conf` modprobe configuration.

The adjacent `alsa-state/asound.conf` is present but is not currently added to `SRC_URI` or installed by the append. Confirm the intended default ALSA card before wiring it into the image; see `sources/meta-silence/docs/ai/recipe-review-2026-12-20.md`.

## E-paper

The e-paper recipes use `bcm2835` and describe a Waveshare 2.15-inch G display. `ENABLE_SPI_BUS = "1"` is only a documented local setting. Bitmap paths and package ownership have known inconsistencies tracked in the same recipe review.

Confirm the exact board revision, wiring, display variant, SPI configuration, device tree, ALSA card ordering/default device, and bitmap behavior on hardware. Do not infer compatibility with other Raspberry Pi models from upstream machine files or claim peripheral validation from metadata alone.
