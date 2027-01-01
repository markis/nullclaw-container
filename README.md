# nullclaw-container

A container image that extends the [nullclaw](https://github.com/nullclaw/nullclaw)
binary with a Debian slim runtime and DevOps tooling.

Published to `ghcr.io/markis/nullclaw-container` for `linux/amd64` and
`linux/arm64`.

## Releases

Every push to `main` bumps the patch tag and publishes a new image
(`.github/workflows/publish.yml`).

## Development

Tool versions are pinned in `.config/mise.toml` and checks live in
`.config/hk.pkl`:

```sh
mise install
hk check --all
```

Renovate keeps the base images, tools and actions up to date.
