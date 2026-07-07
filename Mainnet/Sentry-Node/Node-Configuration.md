# Sentry Node Configuration

Do not continue until [Official Mainnet Bundle Validation](../Server/Scaffold-Node.md) passes.

You also need the validator node ID and the validator private P2P endpoint before you start this page.

## 1. Collect The Validator Identity

On the validator server, after the validator home has been initialized, run this from the same shell you used for the validator role:

```bash
docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  comet show-node-id \
  --home /home/nonroot/.kudora
```

Record:

- `KUDORA_VALIDATOR_NODE_ID`
- `KUDORA_VALIDATOR_PRIVATE_ENDPOINT`, for example `10.0.0.10:26656`

## 2. Set The Sentry Variables

```bash
export KUDORA_ROLE="sentry-node"
export KUDORA_ROLE_DIR="${KUDORA_WORKDIR}/${KUDORA_ROLE}"
export KUDORA_HOME_VOLUME="kudora-${KUDORA_ROLE}-home"

mkdir -p "${KUDORA_ROLE_DIR}"

export KUDORA_PUBLIC_P2P_ADDRESS="YOUR_SENTRY_PUBLIC_IP_OR_DNS:26656"
export KUDORA_VALIDATOR_NODE_ID="YOUR_VALIDATOR_NODE_ID"
export KUDORA_VALIDATOR_PRIVATE_ENDPOINT="10.0.0.10:26656"
export KUDORA_SEEDS=""
export KUDORA_COMBINED_PERSISTENT_PEERS="${KUDORA_VALIDATOR_NODE_ID}@${KUDORA_VALIDATOR_PRIVATE_ENDPOINT},ID@HOST:26656"
```

The public peer list must include real Kudora network peers in addition to the validator.
If you only have seeds, keep:

```bash
export KUDORA_SEEDS="ID@HOST:26656,ID@HOST:26656"
export KUDORA_COMBINED_PERSISTENT_PEERS="${KUDORA_VALIDATOR_NODE_ID}@${KUDORA_VALIDATOR_PRIVATE_ENDPOINT}"
```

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

## 4. Persist The Sentry Config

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
  config set -s config p2p.addr_book_strict false \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config p2p.pex true \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config p2p.private_peer_ids "${KUDORA_VALIDATOR_NODE_ID}" \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set -s config p2p.unconditional_peer_ids "${KUDORA_VALIDATOR_NODE_ID}" \
  --home /home/nonroot/.kudora
```

## 5. Create The Compose File

```bash
cat > "${KUDORA_ROLE_DIR}/docker-compose.yml" <<'EOF'
services:
  kudora-sentry:
    image: ${KUDORA_IMAGE}
    platform: ${DOCKER_DEFAULT_PLATFORM:-linux/amd64}
    container_name: kudora-sentry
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
      - --p2p.external-address
      - ${KUDORA_PUBLIC_P2P_ADDRESS}
      - --p2p.seeds
      - ${KUDORA_SEEDS}
      - --p2p.persistent_peers
      - ${KUDORA_COMBINED_PERSISTENT_PEERS}
      - --genesis_hash
      - ${GENESIS_HASH}
    ports:
      - "26656:26656"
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

## 6. Start The Sentry

```bash
cd "${KUDORA_ROLE_DIR}"
docker compose up -d
docker compose ps
```

[➡️ Next: Sentry Verification](./Verification.md)
