# Build system

## Inputs and configuration

`sync.sh <configuration>` selects a YAML Ansible playbook under `tools/layers-mngt/`; the playbook checks out Poky, meta-openembedded, meta-raspberrypi, and meta-silence into `sources/`. Synchronization requires Ansible and access to the configured Git remotes.

`build/conf/bblayers.conf` sets `BSPDIR` relative to its location and lists the Poky, meta-openembedded, meta-raspberrypi, and meta-silence layers. No `build/conf/local.conf` is tracked. The README gives suggested local variables for machine, distro, bootloader, SPI, timezone, ConnMan, and Commutator configuration. Treat the resulting file and generated credential-bearing outputs as private.

Use [the versioning checklist](versioning.md) before building so that the selected playbook, actual commits, product version, and effective configuration are recorded separately.

## Container and environment

`docker/Dockerfile` defines the container build host. `docker/run.sh` builds/runs it, mounts the project at `/workdir`, and has host prerequisites documented in the script and README. `docker/docker-entrypoint.sh` configures the container user and sources `/workdir/sources/poky/oe-init-build-env` for interactive shells.

The corresponding host-side path is `sources/poky/oe-init-build-env`. Sourcing the environment does not itself invoke BitBake or validate the configuration.

## Image recipes

The canonical image inventory and composition are maintained in [`sources/meta-silence/docs/ai/recipes.md`](../../sources/meta-silence/docs/ai/recipes.md). Do not invent a target from a historical README entry; inspect `sources/meta-silence/recipes-core/images/` and the effective layer revision.

The README documents `time nice ionice bitbake <image>` as the build invocation. Run a build only when requested. Parsing, dependency resolution, packaging, and hardware behavior require their own evidence; a documentation review provides none of them.

## Artifacts and generated state

`.gitignore` excludes `build/tmp`, caches, sstate, buildhistory, downloads, local configuration, and related generated state. Do not hand-edit or commit these outputs. Artifact formats and deployment paths depend on the effective machine and layer metadata.
