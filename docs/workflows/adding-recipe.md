# Adding or changing a recipe

1. Check the root and affected nested Git statuses. Put product-owned recipes and appends in `sources/meta-silence`; identify the exact upstream recipe before adding a `.bbappend`.
2. Read the canonical product guidance in `sources/meta-silence/docs/ai/recipes.md`, `dependencies.md`, and `workflows.md`, then inspect the actual recipe and adjacent files.
3. Declare build-time dependencies in `DEPENDS`, runtime dependencies in `RDEPENDS:${PN}`, and image membership in the appropriate image recipe or package group. Define installation and packaging explicitly.
4. Keep external source revisions intentional. Do not silently replace pinned `SRCREV` values or describe `${AUTOREV}` and moving branches as reproducible.
5. Keep patches and support files with their recipe. Check applicability against the fetched source and submodule revisions; preserve custom `do_patch` ordering where required.
6. Treat credentials substituted into configuration or units as secrets. Determine every affected image and machine, and treat hardware-specific changes as requiring Raspberry Pi validation.
7. For service changes, record the intended boot/cron policy first. Connected Clock and Commutator must start at boot; see `sources/meta-silence/docs/ai/recipe-review-2026-12-20.md`.
8. Run only metadata checks, package tasks, or builds available and authorized for the task. No project-wide test suite is documented; record unperformed parsing, build, package, and hardware checks.

Relevant examples are `connected-clock.bb` (Meson/systemd), Commutator Python recipes (setuptools3/systemd), `epaper-utility.bb` (submodule and patch handling), and `linux-raspberrypi_%.bbappend` (hardware customization).
