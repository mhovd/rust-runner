# rust-runner

GitHub Actions self-hosted runner image with Rust preinstalled.

## What's inside

- Base: `myoung34/github-runner`
- Rust via rustup (system-wide in `/opt`)
- Toolchain: `stable` with `rustfmt` and `clippy`
- Build tools: `build-essential`, `pkg-config`, `libssl-dev`, `git`
- Published for `linux/amd64` and `linux/arm64`

## Build and test locally

```bash
# Build the image (replace tag as needed)
docker build -t rust-runner:latest .

# Run the smoke test (builds and lints a small crate as the `runner` user)
docker build --target smoke-test .

# Verify Rust is available for the default user
docker run --rm rust-runner:latest bash -lc "rustc --version && cargo --version && rustup toolchain list"
```

## Pull the published image

```bash
docker pull ghcr.io/mhovd/rust-runner:latest
```

Tags:

| Tag | Updated |
| --- | --- |
| `latest`, `main` | every push to `main` and every nightly build |
| `nightly` | every nightly build |
| `YYYYMMDD` (e.g. `20261205`) | last build of that day; pin to this for reproducible CI or rollback |
| `X.Y.Z` | on `vX.Y.Z` git tags |

Images are rebuilt every night so they pick up both upstream base image changes
and new Rust stable releases. Each build is smoke-tested before it is pushed.
Multi-arch images are built natively (no QEMU emulation) and the published
manifests are signed with [cosign](https://github.com/sigstore/cosign).

## Using in CI

Use this image wherever you need a GitHub runner with Rust ready to go. Ensure the container has the required secrets and registration tokens as per the base image documentation, see https://github.com/myoung34/docker-github-actions-runner .

### Faster builds: persist the cargo cache

Ephemeral runner containers start with an empty crate cache, so every job
downloads its dependencies again. Mount volumes over the cargo registry and git
checkouts to keep them between jobs:

```bash
docker run ... \
  -v cargo-registry:/opt/cargo/registry \
  -v cargo-git:/opt/cargo/git \
  ghcr.io/mhovd/rust-runner:latest
```
