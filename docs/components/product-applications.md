# Product applications

Product application recipes are owned by the independent `sources/meta-silence` repository, separately from the upstream projects fetched through their `SRC_URI` values.

The canonical component, recipe, dependency, and image inventory is in [`sources/meta-silence/docs/ai/recipes.md`](../../sources/meta-silence/docs/ai/recipes.md). Consult that document and the actual recipes before editing; this page intentionally does not duplicate the full inventory.

The documented product areas include Connected Clock, Commutator display/providers, and Waveshare e-paper utilities. Connected Clock and Commutator services are intended to **start at boot**. Existing cron start/stop integration and other recipe findings are tracked in [`sources/meta-silence/docs/ai/recipe-review-2026-12-20.md`](../../sources/meta-silence/docs/ai/recipe-review-2026-12-20.md); that follow-up document does not imply the recipe changes have already been applied.

Image membership is controlled by image recipes and package groups, not by the presence of an application recipe. Source revisions, runtime dependencies, installed files, and hardware requirements must be checked in the active checkout.
