# User And Workspace Setup

This page creates a clean operator workspace and builds the Kudora release image locally.

## Linux Production Recommendation

For a long-running Linux server, use a dedicated user instead of `root`.

```bash
sudo useradd --create-home --shell /bin/bash kudora || true
sudo usermod -aG docker kudora
sudo loginctl enable-linger kudora
sudo su - kudora
```

If you just added yourself to the `docker` group, log out and back in before continuing.

## macOS / Unix Dry-Run

Use your current user account and continue.

## Clone Kudora

```bash
git clone https://github.com/Kudora-Labs/kudora.git
cd kudora
```

## Build The Release Image Locally

The current mainnet operator flow uses the committed release packaging pipeline to build the local runtime image tag:

- `kudora/kudorad:v0.1.0-rc.1`

Run:

```bash
./mk release-docker-build
./mk release-docker-verify
```

This keeps the host clean and builds the release image through Kudora’s Dockerized runner.

## What You Should See

- the local image tag `kudora/kudorad:v0.1.0-rc.1`
- a successful `release-docker-verify` result

Do not continue if the local release image cannot be built or verified.

[➡️ Next: Environment Setup](./Environnement-Setup.md)
