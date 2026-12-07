# ci-image-dotnet

The CircleCI build images for Tibber's .NET repos, published to Docker Hub as `tibber/ci-image-dotnet:<major>.0`. Each
is CircleCI's `cimg/base` plus one .NET SDK, installed with Microsoft's `dotnet-install.sh` after its GPG signature is
verified, plus `gettext-base` and the `trx2junit` .NET tool. `README.md` is the consumer-facing page (tags, how to add a
version). Claude Code loads Tibber's shared plugins from `.claude/settings.json`.

## This repository is public

Anyone can read this repository, its history and its pull requests. Keep internal detail out of code, docs, ADRs,
commit messages and pull request bodies: no internal hostnames, internal service or repository names, ticket ids or
links to internal tools, and no internal process (how deploys or reviews work elsewhere at Tibber, chat channels).
Describe a change in terms of this repository and the public tools it uses. The plugin marketplace in
`.claude/settings.json` is the one internal reference kept here.

## Layout

| Path | What it is |
|---|---|
| `<major>/Dockerfile` | One image per .NET line (`8/` to `11/`), published as tag `<major>.0`. The SDK version is the `--version` passed to `dotnet-install.sh` |
| `.github/renovate.json` | Renovate (the Mend cloud app): the `cimg/base` pin, and a regex manager per directory that bumps the SDK `--version`, each held to its own major |
| `README.md` | Tag table, how the images are built, and the Docker Hub steps for a new .NET version |

## Build and publish

There is no CI in this repo and nothing to run before pushing: Docker Hub's automated build rebuilds every tag from
`main` on each merge and reports a `ci/dockercloud-stage (/<major>)` status on the merge commit. Pull requests get no
build, so a broken Dockerfile shows up only after merge, in those statuses: build a changed directory locally with
Docker before merging it.

Renovate automerges digest, patch and minor bumps of `cimg/base` and of each SDK without any check, because there is
none; the `minimumReleaseAge` of 7 days is the safety margin. Majors stay disabled.

## Conventions

- **ADR before architecture.** A change to what every image installs, a different base than `cimg/base`, or a change to the tag scheme needs an ADR in `docs/decisions/`, committed in the same PR as the code. Routine Renovate bumps and a new .NET line copied from the last one need none.
- **A new .NET line** needs more than a folder: the folder-to-tag mapping lives in Docker Hub, which ignores a new folder
  until someone with admin on the `tibber` Docker Hub organisation adds its build rule. Follow the README's "Adding a new
  .NET version" steps, including the Renovate rules and the tag table row.
