# Anyway Audio's apt repository

Served at <https://anyway-audio.github.io/apt/> by GitHub Pages, from the `.deb` files of
[Anyway Route](https://github.com/Anyway-Audio/anyway-route)'s releases.
`.github/workflows/publish.yml` remakes and re-signs it when a release brings new packages (it
looks every hour). Nothing but this README, the page, the public key, the workflows and the
check of where a package came from is in git: the packages come from the releases.

## What is signed, and what is still trusted

The key signs a package only when `verify-release.sh` passes it: the package's
[build attestation](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/verifying-downloads.md)
says that Anyway Route's release workflow (`.github/workflows/release.yml` in
Anyway-Audio/anyway-route) built that very file, for its release's tag, at that tag's commit,
on anyway-route's `main`, on a runner of GitHub's. The packages released before Anyway Route
made attestations (up to 0.1.0-beta.3) pass by their SHA-256, pinned in `unattested.sha256`;
nothing is ever added to that list. Any other file found in a release is refused: the run
fails, nothing is signed, and the repository stays as it was. It is checked twice, the second
time on the runner that signs, which runs no code from anyway-route and takes nothing from
another job but the packages: it makes the index itself, with `make-repo.sh` here (a copy of
anyway-route's `packaging/debian/make-repo.sh`, kept the same by hand). The signing job runs
under the environment `signing`, where the key is kept: with its required reviewer, a person
approves each new set of packages. `test-verify-release.sh` and `.github/workflows/test.yml`
test the check.

So the signature means "Anyway Route's release workflow built this", not only "this was on
GitHub". Still trusted: GitHub (its runners, and its account of which workflow ran, on which
ref), Sigstore (the attestations' signatures), and whoever can change anyway-route's `main`,
this repository's `main`, or approve in the environment.

Adding it and installing: see the page, or anyway-route's `docs/getting-started/`. The signing
key's public half is `anyway-archive-keyring.asc`; its private half is the secret
`APT_SIGNING_KEY`, in the environment `signing` (how it was made: anyway-route's `docs/packaging/apt.md`).

Licence: AGPL-3.0-or-later.
