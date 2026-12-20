# Silence OS architecture

## Scope

The root README identifies Silence OS as a Yocto Linux distribution intended for a Raspberry Pi Zero WH with Wi-Fi and a HiFiBerry DAC+ Zero. The root repository contains source synchronization, the build container, `build/conf/bblayers.conf`, and project-wide documentation. Product recipes live in the independent `sources/meta-silence` Git checkout.

## Layers and product composition

`build/conf/bblayers.conf` supplies Poky (`meta`, `meta-poky`, `meta-yocto-bsp`), OpenEmbedded (`meta-oe`, `meta-networking`, `meta-python`), `meta-raspberrypi`, and `meta-silence`. The product distro derives from Poky and selects systemd and `usrmerge`.

The canonical inventory of product images, recipes, and their declared composition is in [`sources/meta-silence/docs/ai/recipes.md`](../../sources/meta-silence/docs/ai/recipes.md). Image declarations show intent, not successful package resolution or a validated build. See also [layers](layers.md), [build system](build-system.md), and [dependencies](dependencies.md).

## Hardware and boot

The README proposes local machine, bootloader, SPI, timezone, and Wi-Fi settings; these are examples, not committed configuration. Product appends add HiFiBerry device-tree and boot configuration. The actual machine, effective bootloader selection, and resulting boot chain must be established from the effective configuration and generated artifacts. See [boot process](boot-process.md) and [hardware integration](../components/hardware-integration.md).

Connected Clock and Commutator services are intended to start at boot. Existing cron integration is tracked separately in the product layer's recipe review; it must not be “fixed” by disabling the required boot activation.

## Source and release model

`sync.sh` invokes Ansible playbooks under `tools/layers-mngt/` to populate independent Git checkouts under `sources/`. Release playbooks pin commits; `develop.yml` follows moving branches. The selected playbook and actual checkout can therefore differ.

Use the [versioning checklist](versioning.md) to distinguish the Yocto release, Poky version, Silence OS version, synchronization revisions, recipe `SRCREV` values, and effective local configuration. Dated checkout evidence belongs in `docs/validation/`, not in this durable overview.

## Evidence limits

Repository files establish declared intent only. They do not prove successful parsing, dependency resolution, packaging, image build, boot, Wi-Fi, audio, display behavior, or update/security policy. Record performed and unperformed checks explicitly in the relevant validation report.
