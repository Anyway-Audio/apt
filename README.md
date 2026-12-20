# Anyway Audio's apt repository

Served at <https://anyway-audio.github.io/apt/> by GitHub Pages, from the `.deb` files of
[Anyway Route](https://github.com/Anyway-Audio/anyway-route)'s releases.
`.github/workflows/publish.yml` remakes and re-signs it every hour when a release brings new
packages. Nothing but this README, the page, the public key and the workflow is in git: the
packages come from the releases.

Adding it and installing: see the page, or anyway-route's `docs/getting-started/`. The signing
key's public half is `anyway-archive-keyring.asc`; its private half is the secret
`APT_SIGNING_KEY` (how it was made: anyway-route's `docs/packaging/apt.md`).

Licence: AGPL-3.0-or-later.
