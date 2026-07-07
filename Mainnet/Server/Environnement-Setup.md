# Environment Setup

This page defines the shared variables used by the rest of the guide.

Keep the same shell open while you work.

## Export The Shared Variables

```bash
export KUDORA_VERSION="v0.1.0-rc.1"
export KUDORA_IMAGE="kudora/kudorad:${KUDORA_VERSION}"
export KUDORA_CHAIN_ID="kudora_12000-1"
export KUDORA_EVM_CHAIN_ID="120001"
export KUDORA_EXPECTED_ETH_CHAIN_ID="0x1d4c1"
export KUDORA_NETWORK_REPO="https://github.com/Kudora-Labs/kud-network-mainnet.git"
export KUDORA_WORKDIR="${HOME}/kudora-mainnet"
export KUDORA_NETWORK_DIR="${KUDORA_WORKDIR}/network"
```

## Apple Silicon Note

If you are on Apple Silicon, keep the release image on the tested runtime platform:

```bash
export DOCKER_DEFAULT_PLATFORM="linux/amd64"
```

If you are on a standard Linux `amd64` server, you can skip that line.

## Choose Your Role And Moniker

Set the role you want to run on this server:

```bash
export KUDORA_ROLE="full-node"
```

Allowed values in this guide:

- `full-node`
- `sentry-node`
- `validator-node`

Now set your node moniker:

```bash
export KUDORA_MONIKER="your-moniker"
```

Then define the role directories:

```bash
export KUDORA_ROLE_DIR="${KUDORA_WORKDIR}/${KUDORA_ROLE}"
export KUDORA_HOME_VOLUME="kudora-${KUDORA_ROLE}-home"

mkdir -p "${KUDORA_ROLE_DIR}"
```

## Why These Variables Matter

- `KUDORA_IMAGE` keeps the runtime pinned to the release you tested
- `KUDORA_CHAIN_ID` avoids accidental chain mixups
- `KUDORA_HOME_VOLUME` is the Docker volume that stores the node state
- `KUDORA_WORKDIR` keeps your role files and the official network bundle together in one predictable place

[➡️ Next: Official Mainnet Bundle Validation](./Scaffold-Node.md)
