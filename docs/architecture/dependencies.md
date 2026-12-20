# Dependencies and component relationships

## Layer graph

`build/conf/bblayers.conf` supplies the Poky core/distribution/BSP layers, three meta-openembedded sublayers, meta-raspberrypi, and meta-silence. Layer dependencies declared through `LAYERDEPENDS` are distinct from recipe dependencies and from the mere presence of a path in `BBLAYERS`.

Inspect every configured layer's current `conf/layer.conf` before changing the layer set. In particular, the absence of a `LAYERDEPENDS` declaration in `meta-silence` does not prove that its distro and recipes need no metadata from the other layers. The canonical layer inventory is in [layers.md](layers.md).

## Product dependencies

The canonical recipe-level dependency and image-composition documentation is maintained in the product repository:

- [`sources/meta-silence/docs/ai/dependencies.md`](../../sources/meta-silence/docs/ai/dependencies.md)
- [`sources/meta-silence/docs/ai/recipes.md`](../../sources/meta-silence/docs/ai/recipes.md)

Keep `DEPENDS` (build time), `RDEPENDS` (runtime), and `IMAGE_INSTALL`/package-group membership (image composition) distinct. A recipe's existence does not prove that its providers resolve or that it is installed in an image.

## Security and maintenance

Wi-Fi credentials and service tokens can enter recipe task inputs and generated configuration or systemd units. Keep them out of commits, documentation, diffs, and logs. The base image requests a read-only root filesystem, while the development image declares debug features and Dropbear; review the effective access policy before producing a release image.

No OTA/update mechanism, package-feed policy, signing setup, or vulnerability workflow should be inferred without inspecting the effective metadata. Record any such policy separately when it is actually implemented.
