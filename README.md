# gitea-runtime

The Fremkit container recipe for running [Gitea](https://github.com/go-gitea/gitea).
Click "Gitea" in the Fremkit dashboard and an environment running
Gitea boots in seconds — no setup steps.

This repo is the canonical landing for the curated Gitea template
in Fremkit. It does NOT contain Gitea's source code; it pulls the
official upstream image at runtime via the devcontainer config below. The
upstream project lives at https://github.com/go-gitea/gitea.

## What's in here

- `.devcontainer/devcontainer.json` — Fremkit container recipe (image
  digest pinned, ports forwarded, postStart command configured)

## License

MIT for this recipe (Voidraft LLC). The Gitea image itself is
distributed under its own license — see https://github.com/go-gitea/gitea for details.
