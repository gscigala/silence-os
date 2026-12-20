# Layer inventory

Layer paths below are relative to the repository root. The configured set comes from `build/conf/bblayers.conf`; inspect that file and the actual checkouts before making changes.

| Layer | Responsibility |
|---|---|
| `sources/poky/meta` | OpenEmbedded core metadata and recipes |
| `sources/poky/meta-poky` | Poky distribution metadata |
| `sources/poky/meta-yocto-bsp` | Reference BSP metadata |
| `sources/meta-openembedded/meta-oe` | Additional OpenEmbedded recipes |
| `sources/meta-openembedded/meta-networking` | Networking recipes |
| `sources/meta-openembedded/meta-python` | Python recipes |
| `sources/meta-raspberrypi` | Raspberry Pi machine, BSP, boot, and kernel support |
| `sources/meta-silence` | Product distro, images, application recipes, and local appends |

Each layer's `conf/layer.conf` is authoritative for its collection, priority, compatibility, and declared dependencies. `meta-silence` currently declares collection `silence-layer` and Scarthgap compatibility; re-read the file rather than assuming those values remain unchanged.

The product distro requires Poky's distro configuration and optionally includes `conf/machine/${MACHINE}-extra.conf`. In BitBake, `include` is optional while `require` is mandatory. If the optional file is absent from `meta-silence`, inspect all `BBPATH` entries and the effective configuration to determine whether another layer supplies it or whether expected machine settings are missing. Do not infer a parsing error from its absence alone.

`tools/layers-mngt/*.yml` selects source revisions independently of recipe `SRCREV` values. Release playbooks use commit pins, while `develop.yml` uses moving branches. Nested checkouts are separate Git repositories and are not tracked as root-repository files. Use [the versioning checklist](versioning.md) for reproducible version evidence.

The README's explicit target example is `raspberrypi0-wifi`. Upstream machine definitions do not by themselves establish additional supported Silence OS targets.
