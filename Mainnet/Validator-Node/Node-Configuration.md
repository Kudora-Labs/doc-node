# Validator Node Configuration

Do not continue until:

- [Official Mainnet Bundle Validation](../Server/Scaffold-Node.md) passes
- your sentry node is already configured
- you know the sentry node ID and the sentry private P2P endpoint

This page configures the validator runtime node.
It does not submit a `create-validator` transaction for you.

A healthy validator node can still show `voting_power = 0` until the validator has actually been bonded on-chain.

## What This Page Does Not Do

This runbook gets the validator runtime online behind a sentry.

You still need a separate, coordinated mainnet operator step for:

- validator operator key management
- account funding
- the actual `create-validator` transaction
- any launch-window instructions published by Kudora

Do not improvise those steps from this page alone.

## 1. Collect The Sentry Identity

On the sentry server, run:

```bash
docker exec kudora-sentry /usr/local/bin/kudorad comet show-node-id \
  --home /home/nonroot/.kudora
```

Record:

- `KUDORA_SENTRY_NODE_ID`
- `KUDORA_SENTRY_PRIVATE_ENDPOINT`, for example `10.0.0.20:26656`

## 2. Set The Validator Variables

```bash
export KUDORA_ROLE="validator-node"
export KUDORA_ROLE_DIR="${KUDORA_WORKDIR}/${KUDORA_ROLE}"
export KUDORA_HOME_VOLUME="kudora-${KUDORA_ROLE}-home"

mkdir -p "${KUDORA_ROLE_DIR}"

export KUDORA_SENTRY_NODE_ID="YOUR_SENTRY_NODE_ID"
export KUDORA_SENTRY_PRIVATE_ENDPOINT="10.0.0.20:26656"
export KUDORA_VALIDATOR_P2P_BIND_IP="10.0.0.10"
export KUDORA_COMBINED_PERSISTENT_PEERS="${KUDORA_SENTRY_NODE_ID}@${KUDORA_SENTRY_PRIVATE_ENDPOINT}"
export KUDORA_SEEDS=""
```

For a single-machine lab only, you may temporarily use:

```bash
export KUDORA_VALIDATOR_P2P_BIND_IP="127.0.0.1"
```

Do not use that for a real multi-server sentry deployment.

## 3. Rebuild The Home For This Role

```bash
docker volume rm -f "${KUDORA_HOME_VOLUME}" >/dev/null 2>&1 || true
docker volume create "${KUDORA_HOME_VOLUME}" >/dev/null

docker run --rm \
  -v "${KUDORA_HOME_VOLUME}:/data" \
  busybox sh -c 'mkdir -p /data && chown -R 65532:65532 /data'

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  init "${KUDORA_MONIKER}" \
  --chain-id "${KUDORA_CHAIN_ID}" \
  --home /home/nonroot/.kudora

docker run --rm \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  -v "${KUDORA_NETWORK_DIR}:/network:ro" \
  busybox sh -c 'cp /network/genesis.json /home/nonroot/.kudora/config/genesis.json'
```

## 4. Persist The Validator Config

```bash
docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set client chain-id "${KUDORA_CHAIN_ID}" \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config rpc.laddr tcp://0.0.0.0:26657 \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config p2p.pex false \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config p2p.addr_book_strict false \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config p2p.unconditional_peer_ids "${KUDORA_SENTRY_NODE_ID}" \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config consensus.double_sign_check_height 10 \
  --home /home/nonroot/.kudora
```

## 5. Create The Compose File

```bash
cat > "${KUDORA_ROLE_DIR}/docker-compose.yml" <<'EOF'
services:
  kudora-validator:
    image: ${KUDORA_IMAGE}
    platform: ${DOCKER_DEFAULT_PLATFORM:-linux/amd64}
    container_name: kudora-validator
    working_dir: /home/nonroot
    environment:
      HOME: /home/nonroot
      TMPDIR: /tmp
      XDG_CACHE_HOME: /tmp/.cache
    command:
      - start
      - --home
      - /home/nonroot/.kudora
      - --minimum-gas-prices
      - 0akud
      - --rpc.laddr
      - tcp://0.0.0.0:26657
      - --evm.evm-chain-id
      - "120001"
      - --p2p.seeds
      - ${KUDORA_SEEDS}
      - --p2p.persistent_peers
      - ${KUDORA_COMBINED_PERSISTENT_PEERS}
      - --genesis_hash
      - ${GENESIS_HASH}
    ports:
      - "${KUDORA_VALIDATOR_P2P_BIND_IP}:26656:26656"
      - "127.0.0.1:26657:26657"
    volumes:
      - kudora-home:/home/nonroot/.kudora
    restart: unless-stopped
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "7"

volumes:
  kudora-home:
    external: true
    name: ${KUDORA_HOME_VOLUME}
EOF
```

## 6. Start The Validator Node

```bash
cd "${KUDORA_ROLE_DIR}"
docker compose up -d
docker compose ps
```

[➡️ Next: Validator Verification](./Verification.md)
