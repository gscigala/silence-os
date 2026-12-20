# Build workflow

## Documented steps

1. Install Docker Engine and Ansible as required by `README.md`.
2. Select and run a synchronization configuration with `./sync.sh <configuration>`. Record the selected playbook and actual nested commits.
3. Start the build container with `docker/run.sh` after checking its host prerequisites.
4. Use `sources/poky/oe-init-build-env` to set up the host-side build environment. The container entrypoint uses the corresponding `/workdir/sources/poky/oe-init-build-env` path.
5. Create or review the ignored `build/conf/local.conf` using the README example only as a starting point. Do not commit or log secrets. Confirm effective non-sensitive `MACHINE` and `DISTRO` values.
6. Inspect the canonical image list in `sources/meta-silence/docs/ai/recipes.md` and the actual `recipes-core/images/` directory.
7. When a build is explicitly requested, use the documented `time nice ionice bitbake <image>` invocation and preserve its result as build evidence.

Use [the versioning checklist](../architecture/versioning.md) to avoid confusing Yocto, Poky, Silence OS, synchronization, and application-source versions.

## Validation limits

No target is considered tested merely because its recipe exists or its name appears in documentation. Parsing, dependency resolution, packaging, image construction, boot, and hardware behavior are separate checks. See `sources/meta-silence/docs/ai/validation.md` for the product-layer validation matrix and record any checks that could not run.
