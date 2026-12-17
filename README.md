# lingarr-image

Builds Lingarr with the batch-contract patch, rebuilt from a pinned upstream commit and publishes it as `ghcr.io/spyrospsarras/lingarr`. Its history comes from [SpyrosPsarras/epaflix](https://github.com/SpyrosPsarras/epaflix), the homelab GitOps repo, which deploys it by pinned digest or version. Nothing here deploys anything.

The workflow in `.github/workflows/` tests every change and publishes only from `main`. Renovate keeps the dependencies current (`renovate.json`).

`lingarr-ghcr-cleanup.yml` deletes old package versions by hand. GitHub's package delete API accepts only a classic token, so it needs a repository secret `GHCR_DELETE_TOKEN` that the owner creates and adds here; until then the workflow fails at its first step and deletes nothing.

The provider-pin check (`test-provider-pin.sh`) stays in the GitOps repo, next to the SQL and settings it tests, and runs there before a new image is pinned.
