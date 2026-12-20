# Architecture decisions visible in metadata

This page records implementation choices visible in files or explicitly confirmed by the project owner. It does not infer historical rationale or claim that the choices were validated by a build.

| Decision | Evidence | Validation status |
|---|---|---|
| Raspberry Pi Zero WH is the documented target | `README.md` hardware section and suggested `MACHINE` | Hardware validation not established by documentation |
| Product distro derives from Poky and uses systemd + usrmerge | `sources/meta-silence/conf/distro/silence.conf` | Effective parse/build not established here |
| Base image requests a read-only root filesystem | `sources/meta-silence/recipes-core/images/silence-image.bb` | Generated image not inspected here |
| ConnMan is installed and configured with a product Wi-Fi service | Image recipe and ConnMan append/config | Credentials and runtime behavior remain private/unverified |
| HiFiBerry DAC overlay is added to kernel and deployed boot config | Linux and rpi-config appends | Target audio validation required |
| Layers are synchronized using Ansible playbooks with branches or commit pins | `sync.sh`, `tools/layers-mngt/*.yml` | Selected playbook and actual commits must be recorded |
| Containerized build host is provided | `docker/Dockerfile`, `docker/run.sh` | No container build run for the documentation changes |
| Connected Clock and Commutator services start at boot | Project-owner decision confirmed on 2026-12-20; recorded in both `AGENTS.md` files | Existing cron integration requires separate recipe review |

Open configuration questions: README U-Boot/SPI values are examples rather than committed defaults, and no update/signing policy is established by the inspected files. The optional machine-extra include must be evaluated through `BBPATH` and effective configuration, not treated as an automatic parsing error.
