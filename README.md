# LaTeX

Multi-platform Docker image and GitHub Action to run LaTeX (`texlive`, `latexmk`, `pdflatex`, `biber`, `chktex`, `lacheck`...).

Use it as a [GitHub Action](#use-as-a-github-action) or as a [Docker image](https://hub.docker.com/r/leplusorg/latex).

[![Dockerfile](https://img.shields.io/badge/GitHub-Dockerfile-blue)](latex/Dockerfile)
[![Docker Build](https://github.com/leplusorg/docker-latex/actions/workflows/docker-build-push.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-latex/actions?query=workflow:"Docker"+branch:main)
[![Action Test](https://github.com/leplusorg/docker-latex/actions/workflows/action-test.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-latex/actions?query=workflow:"Action%20Test"+branch:main)
[![Docker Stars](https://img.shields.io/docker/stars/leplusorg/latex)](https://hub.docker.com/r/leplusorg/latex)
[![Docker Pulls](https://img.shields.io/docker/pulls/leplusorg/latex)](https://hub.docker.com/r/leplusorg/latex)
[![Docker Version](https://img.shields.io/github/v/release/leplusorg/docker-latex?sort=semver)](https://hub.docker.com/r/leplusorg/latex)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/10068/badge)](https://www.bestpractices.dev/projects/10068)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/leplusorg/docker-latex/badge)](https://securityscorecards.dev/viewer/?uri=github.com/leplusorg/docker-latex)

## Example

Assuming that you have a file `foo.tex` in your current working directory that you want to convert into a PDF `foo.pdf`:

**Mac/Linux**

```bash
docker run --rm -t --user="$(id -u):$(id -g)" --net=none -v "$(pwd):/tmp" leplusorg/latex latexmk -outdir=/tmp -pdf /tmp/foo.tex
```

**Windows**

In `cmd`:

```batch
docker run --rm -t --net=none -v "%cd%:/tmp" leplusorg/latex latexmk -outdir=/tmp -pdf /tmp/foo.tex
```

In PowerShell:

```pwsh
docker run --rm -t --net=none -v "${PWD}:/tmp" leplusorg/latex latexmk -outdir=/tmp -pdf /tmp/foo.tex
```

## Help

To know more command-line options of `latexmk`:

```bash
docker run --rm --net=none leplusorg/latex latexmk -h
```

## Use as a GitHub Action

This repository is also a GitHub Action, so you can run any of the tools
bundled in the image (`latexmk`, `pdflatex`, `biber`, `chktex`, `lacheck`,
`pandoc`, `make`, `git`, `curl`...) directly in a workflow, without writing
your own `docker run` command.

```yaml
jobs:
  build-pdf:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7.0.1
        with:
          # Don't leave the workflow token in .git/config, where the container
          # could read it from the mounted workspace.
          persist-credentials: false
      - name: Compile the LaTeX document
        uses: leplusorg/docker-latex@main
        with:
          args: latexmk -interaction=nonstopmode -pdf foo.tex
```

The command runs against your checked-out repository (`$GITHUB_WORKSPACE`),
as the workflow's own user, so any files it produces (such as `foo.pdf`
above) are written back next to your sources and owned by the runner user.

### Network access

By default the container runs with **no network access** (`network: none`).
This is enough for compiling documents whose sources and figures are in the
repository, and it means that even a compromised image or a malicious document
could not send anything out of the runner.

If your command needs the network, for example downloading remote figures or
running `git` or `curl`, enable it explicitly:

```yaml
- name: Compile the LaTeX document
  uses: leplusorg/docker-latex@main
  with:
    network: default
    args: make pdf
```

When a command fails while the network is disabled, the action logs a notice
reminding you of this setting.

### Keeping the workflow token out of the container

The container only sees your workspace, not the workflow's environment or
secrets. However, `actions/checkout` stores the workflow's `GITHUB_TOKEN` in
`.git/config` by default, and that file is inside the mounted workspace. You
can keep the token out of reach in either of these ways:

- **Recommended:** set `persist-credentials: false` on `actions/checkout`, as in
  the examples above, unless a later step needs to push with that token.
- Keep the default `network: none`, so that even if the token can be read it
  cannot be sent anywhere.

Doing both gives the strongest protection. If you need both network access
and persisted credentials, consider running this action before the steps that
need the token, or checking out with a token that has only `contents: read`
permission.

### Choosing the version

The action runs the `leplusorg/latex` image matching the release you pin it
to: `leplusorg/docker-latex@v2027.1.0` runs image `leplusorg/latex:2027.1.0`.
The action reads the version from its own code (the [`VERSION`](VERSION) file,
which is also what names each release), so pinning to the release's full
commit SHA works the same way and is the safest option, since a SHA cannot be
moved like a tag can.

Versions are calendar versions, `YYYY.M.PATCH`: the image is released every
month with the package updates merged since the previous release, and the
patch number is only increased when a second release is needed in the same
month. Each release is tagged `2027.1.0`, `2027.1` and `2027` for the default
Debian variant, and the same tags with a `-debian` or `-alpine` suffix name
each variant (see [Debian vs Alpine](#debian-vs-alpine)). A full version tag
such as `2027.1.0` only ever points at the single build published for that
release, while the shorter tags and `latest` move with each release, so pin
the full version. `leplusorg/latex:main` is rebuilt at least once a week from
the current Debian packages (see [Release schedule](#release-schedule)), but it
is a moving tag, not a release, so it is not recommended for pinning.

A commit that is not a release (for example a branch, or `@main`) runs the
image named by its own `VERSION` file, which is normally the latest release
before it. If that version has not been released yet (for example on the pull
request that bumps `VERSION`), the action logs a warning and uses the `latest`
image instead. You can always select a specific tag explicitly with the
`version` input, for example to run the Alpine variant:

```yaml
- uses: leplusorg/docker-latex@main
  with:
    version: 2027.1.0-alpine
    args: latexmk -interaction=nonstopmode -pdf foo.tex
```

> [!NOTE]
> The examples above use `@main` because this action has not been included in
> a release yet. Once it has, pin it to that release's full commit SHA (with
> the version in a trailing comment, for example
> `@1234567890abcdef1234567890abcdef12345678 # v2027.1.0`), which is the safest
> form since a SHA cannot be moved like a tag can, and which Dependabot and
> Renovate can keep up to date.

### Inputs

| Input     | Required | Default        | Description                                                                                                        |
| --------- | -------- | -------------- | ------------------------------------------------------------------------------------------------------------------ |
| `args`    | yes      |                | Command to run inside the container. Interpreted by `/bin/sh`, so pipes, redirects and multiple commands work.     |
| `version` | no       | pinned release | Tag of the `leplusorg/latex` image to run, e.g. `2027.1.0`, or `2027.1.0-alpine` for the Alpine variant.           |
| `workdir` | no       | `.`            | Directory, relative to the workspace, in which to run the command.                                                 |
| `network` | no       | `none`         | Docker network mode. Set to `default` if the command needs network access (see [Network access](#network-access)). |

### Action security

This action is designed to minimise supply-chain risk for its users:

- It runs a **published, signed** image of `leplusorg/latex`. Set `version` to a
  full version tag such as `2027.1.0` (see [Choosing the
  version](#choosing-the-version)) to pin the single build that was published
  for that release.
- The `args` input is passed to the container through an environment variable
  and is **never interpolated into the runner's shell**, so it cannot inject
  commands into the runner. Your command is only ever evaluated inside the
  sandboxed container.
- The container runs unprivileged (`--security-opt no-new-privileges`, mapped
  to the workflow user), and has **no network access by default**
  (`network: none`), so nothing can be sent out of the runner unless you opt
  in.

For the strongest guarantees, pin the action to the full commit SHA of a
release rather than to a tag or to `@main`, and check out without persisting
the workflow token (see
[Keeping the workflow token out of the container](#keeping-the-workflow-token-out-of-the-container)).

Each `leplusorg/latex` image is published and signed with
[Sigstore](#sigstore) by this repository's own workflow.

### Requirements

The action uses Docker and therefore requires a Linux runner (for example
`ubuntu-latest`) with Docker available, which is the case for GitHub-hosted
Linux runners.

## texlive vs texlive-full

Version 1 of this image was using the
[texlive-full](https://packages.debian.org/search?keywords=texlive-full&searchon=names&exact=1&suite=all&section=all)
Debian package to include as much TeX Live packages pre-installed as
possible. But the resulting Docker image was over 4 GB making it slow
to download and breaking some CI/CD disk limits (including the free
tier of GitHub Actions that I use). To keep the image usable by as many
people as possible, I decided with version 2 and above to switch
to the default
[texlive](https://packages.debian.org/search?keywords=texlive&searchon=names&exact=1&suite=all&section=all)
package.

If you need more TeX Live packages, you have the following options:

- use version 1 of this Docker image (i.e. `leplusorg/latex:1.0.0@sha256:af368a8fda9fea612eb5f54025e0c0735c4d4a3ff67b0853e9e8a804a6a24d64`).
- use the image this fork is based on (i.e. `aergus/latex:latest`).

## Debian vs Alpine

By default these images are based on the
[Debian Linux distribution](https://hub.docker.com/_/debian). They are
released every month under a calendar version (`YYYY.M.PATCH`) carrying the
package updates merged since the previous release, and each release is tagged
both without and with the `-debian` suffix: `2027.1.0` and `2027.1.0-debian`
are the same image, as are `latest` and `latest-debian`. Releases before
`2027.1.0` were only tagged with the suffix. But there is also an
[Alpine Linux](https://hub.docker.com/_/alpine) variant of these images for
people who prefer smaller images, built from the `alpine` branch. Each release
publishes it with the `-alpine` suffix (`2027.1.0-alpine`, `2027.1-alpine`,
`2027-alpine` and `latest-alpine`), built from the head of the `alpine` branch
when the release is published, so the commit it was built from is the one in
its `org.opencontainers.image.revision` label rather than the release's
commit. The `alpine` tag is rebuilt from the current Alpine packages and is
therefore a moving tag rather than a release. Note that
although the risk might be low, Alpine Linux is using an alternative
implementation of the C standard library called Musl which is smaller
but might behave differently from the more widely used GNU C
library. Hopefully Alpine's TeX package maintainers are thoroughly
testing the ports but if you encounter any weird behavior with the
`alpine` variant, we recommend trying the latest `debian` variant to
see if the issue persists.

## Release schedule

A new version is released automatically every month, on the third Tuesday. At
14:21 UTC that day, a workflow opens a pull request that bumps the
[`VERSION`](VERSION) file to `YYYY.M.0` for the current month, and the pull
request merges itself once the required checks pass. The merge creates the
`vYYYY.M.0` GitHub release, which builds the Debian image from the release's
commit and the Alpine variant from the head of the `alpine` branch, and
publishes them as `YYYY.M.0` and `YYYY.M.0-alpine`, moving the shorter tags and
`latest` with them (see [Debian vs Alpine](#debian-vs-alpine)). So the
release normally comes out the same day, later only if a check fails and has
to be fixed first.

Additional releases in the same month (`YYYY.M.1` and so on) are only made by
hand, when a fix cannot wait for the next monthly release.

Between releases, the `main` tag is rebuilt on every change to the `main`
branch and every Sunday (scheduled at 00:21 UTC, although GitHub may start it
later), so that it picks up the latest package updates. The weekly rebuild is
also tagged `nightly`. Both are moving tags, not releases, so they are not
recommended for pinning. The `alpine` tag is rebuilt the same way from the
`alpine` branch.

## Software Bill of Materials (SBOM)

To get the SBOM for the latest image (in SPDX JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/latex --format '{{ json (index .SBOM "linux/amd64").SPDX }}'
```

Replace `linux/amd64` by the desired platform (`linux/amd64`, `linux/arm64` etc.).

## Provenance

To get the provenance for the latest image (in JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/latex --format '{{ json .Provenance }}'
```

## Sigstore

[Sigstore](https://docs.sigstore.dev) is trying to improve supply
chain security by allowing you to verify the origin of an
artifact. You can verify that the image that you use was actually
produced by this repository. This means that if you verify the
signature of the Docker image, you can trust the integrity of the
whole supply chain from code source, to CI/CD build, to distribution
on Maven Central or wherever you got the image from.

You can use the following command to verify the latest image using its
sigstore signature attestation:

```bash
cosign verify leplusorg/latex --certificate-identity-regexp 'https://github\.com/leplusorg/docker-latex/\.github/workflows/.+' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

The output should look something like this:

```text
Verification for index.docker.io/leplusorg/latex:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates

[{"critical":...
```

For instructions on how to install `cosign`, please read this [documentation](https://docs.sigstore.dev/cosign/system_config/installation/).

## Request new tool

Please use [this link](https://github.com/leplusorg/docker-latex/issues/new?assignees=thomasleplus&labels=enhancement&template=feature_request.md&title=%5BFEAT%5D) (GitHub account required) to request that a new tool be added to the image. I am always interested in adding new capabilities to these images.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
