# Server Prerequisites

This page prepares a clean machine for the Kudora Docker workflow.

You do not need to install:

- Go
- Make
- jq
- protobuf tooling
- Cosmovisor
- a host `kudorad`

You only need:

- Docker
- `git`
- a POSIX shell

## Linux Server Path

The commands below target Ubuntu or Debian style servers.

```bash
sudo apt update
sudo apt install -y ca-certificates curl git gnupg

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker

docker version
docker compose version
git --version
```

## macOS / Unix Dry-Run Path

For a local rehearsal on macOS, install Docker Desktop and `git`.

If you already use Homebrew:

```bash
brew install --cask docker
brew install git
open -a Docker

docker version
docker compose version
git --version
```

If you do not use Homebrew, install Docker Desktop from the official Docker package and install `git` with:

```bash
xcode-select --install
```

## What You Should See

- `docker version` returns both client and server information
- `docker compose version` returns a version string
- `git --version` returns a version string

If Docker daemon access fails, stop here and fix Docker before continuing.

[➡️ Next: User And Workspace Setup](./User-Setup.md)
