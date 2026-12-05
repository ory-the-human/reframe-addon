# reframe add-ons for Home Assistant

Runs [reframe](https://github.com/ory-the-human/reframe), the server that keeps digital photo
frames filled with your photo albums, as a Home Assistant add-on, with its web UI in Home
Assistant's sidebar. Add-ons need Home Assistant OS or a Supervised install.

## Install

1. In Home Assistant, go to **Settings → Add-ons → Add-on store**, open ⋮ → **Repositories**,
   and add `https://github.com/ory-the-human/reframe-addon`.
2. Install **reframe** and start it. It opens in the sidebar.

## Add-ons

- [reframe](reframe/): the latest release. Use this one.
- [reframe (development)](reframe_dev/): built on your machine from reframe's latest code, for
  testing. It can break at any time.

## Development

The **reframe** add-on runs reframe's own image (`ghcr.io/ory-the-human/reframe`, for
`amd64` and `aarch64`), so there's nothing to build here. Its `version` is the reframe release
it runs: reframe's release workflow opens the pull request that raises it once the image is
published. In the add-on, reframe reads its options from `/data/options.json` and serves the
web UI through Ingress; see reframe's `docs/development.md`.

To try a reframe branch, point `REFRAME_REF` in `reframe_dev/Dockerfile` at it on a branch of
this repository, and add the repository to Home Assistant as
`https://github.com/ory-the-human/reframe-addon#<that branch>`.

main only changes through pull requests (squash-merged), and the `Lint` check must pass.
