# Debugging workflow

## Build metadata

- Check the root and each affected nested checkout with `git status --short --branch`; layer directories are independent Git repositories.
- Record the selected synchronization playbook, actual commits, and configured paths in `build/conf/bblayers.conf` using [the versioning checklist](../architecture/versioning.md).
- Inspect effective local configuration without exposing private values; confirm non-sensitive `MACHINE` and `DISTRO` settings.
- If machine-specific settings appear absent, inspect all `BBPATH` entries for `conf/machine/${MACHINE}-extra.conf`. BitBake `include` is optional and its absence is not itself a parse error; `require` is mandatory.
- For recipe issues, trace `SRC_URI`/`SRCREV`, `DEPENDS`, `RDEPENDS`, task overrides, patches, installed files, and image package lists. Pay attention to `${AUTOREV}` and Git submodules.

## Device and boot

Capture the exact image, machine, layer commits, generated deploy files, serial console output, and systemd journal. For audio, verify `config.txt`, deployed overlays, kernel DTB/overlay, ALSA configuration, and the physical DAC. For e-paper, verify SPI, display model, wiring, bitmap paths, and `bcm2835` integration.

For Connected Clock and Commutator, verify both `systemctl is-enabled` and `systemctl is-active`, then inspect whether any cron entry starts or stops the same units. The intended policy is boot startup; see the product layer's dated recipe review for known follow-up.

The repository does not define a canonical flashing procedure or hardware test suite. Do not report device boot, package contents, network behavior, or peripheral operation as verified from metadata alone.
