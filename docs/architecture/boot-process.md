# Boot process

## Evidence in the repositories

The README recommends Raspberry Pi Zero WH hardware and shows example local settings including `MACHINE = "raspberrypi0-wifi"` and `RPI_USE_U_BOOT = "1"`. These examples are not committed or effective configuration.

Product metadata in `sources/meta-silence` adds the HiFiBerry overlay to Raspberry Pi boot configuration and kernel device-tree metadata. The distro optionally includes `conf/machine/${MACHINE}-extra.conf`. Because BitBake `include` is optional, inspect `BBPATH` and the effective configuration rather than treating the file's absence from `meta-silence` as a parsing failure.

## Expected high-level path

For the README's proposed target and settings, the expected path is Raspberry Pi boot firmware reading the generated boot partition configuration, then U-Boot if the effective meta-raspberrypi configuration honors `RPI_USE_U_BOOT`, followed by the Linux kernel/device tree and a systemd userspace. ConnMan provides the intended Wi-Fi integration.

This ordering is a platform-level inference until confirmed by the effective configuration, generated deploy artifacts, and a captured device boot log.

## Validation and unverified details

Record the active `MACHINE`, `DISTRO`, `RPI_USE_U_BOOT`, layer commits, kernel/image artifact formats, boot partition layout, firmware version, kernel command line, root filesystem mounting, and bootloader environment when validating a change.

Connected Clock and Commutator services are intended to start at boot. Validate their enabled/active state without assuming that existing cron entries implement the desired policy; see the product layer's dated recipe review.

No updater or A/B boot mechanism should be inferred from the current documentation. Validate generated artifacts and the actual Raspberry Pi Zero WH/HiFiBerry hardware before deploying boot-related changes.
