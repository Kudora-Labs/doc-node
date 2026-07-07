# Full Node Configuration

Do not continue until [Official Mainnet Bundle Validation](../Server/Scaffold-Node.md) passes.

## Goal

The full node role in this guide:

- joins the Kudora mainnet through the official genesis and peer bundle
- exposes P2P publicly on `26656`
- keeps RPC, REST, gRPC, and EVM JSON-RPC on `127.0.0.1` by default
- runs entirely in Docker

## 1. Set The Full-Node Variables

```bash
export KUDORA_ROLE="full-node"
export KUDORA_ROLE_DIR="${KUDORA_WORKDIR}/${KUDORA_ROLE}"
export KUDORA_HOME_VOLUME="kudora-${KUDORA_ROLE}-home"

mkdir -p "${KUDORA_ROLE_DIR}"

export KUDORA_PUBLIC_P2P_ADDRESS="YOUR_PUBLIC_IP_OR_DNS:26656"
export KUDORA_SEEDS=""
export KUDORA_COMBINED_PERSISTENT_PEERS="ID@HOST:26656,ID@HOST:26656"
```

If Kudora gives you only seeds, keep `KUDORA_SEEDS` filled and set:

```bash
export KUDORA_COMBINED_PERSISTENT_PEERS=""
```

If Kudora gives you only persistent peers, do the reverse.

If both are empty, do not continue.

## 2. Rebuild The Home For This Role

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

## 3. Persist The Full-Node Config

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
  config set app api.enable true \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set app grpc.enable true \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set app grpc-web.enable false \
  --home /home/nonroot/.kudora

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set app json-rpc.enable true \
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
```

## 4. Create The Compose File

```bash
cat > "${KUDORA_ROLE_DIR}/docker-compose.yml" <<'EOF'
services:
  kudora-fullnode:
    image: ${KUDORA_IMAGE}
    platform: ${DOCKER_DEFAULT_PLATFORM:-linux/amd64}
    container_name: kudora-fullnode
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
      - --api.enable=true
      - --grpc.enable=true
      - --grpc.address
      - 0.0.0.0:9090
      - --grpc-web.enable=false
      - --json-rpc.enable
      - --json-rpc.address
      - 0.0.0.0:8545
      - --json-rpc.ws-address
      - 0.0.0.0:8546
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
      - "127.0.0.1:1317:1317"
      - "127.0.0.1:9090:9090"
      - "127.0.0.1:8545:8545"
      - "127.0.0.1:8546:8546"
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

## 5. Start The Full Node

```bash
cd "${KUDORA_ROLE_DIR}"
docker compose up -d
docker compose ps
```

If the node exits immediately, stop and inspect:

```bash
docker compose logs --tail 200
```

[➡️ Next: Full Node Verification](./Verification.md)

[➡️ Optional: Nginx Reverse Proxy](./Nginx-Configuration.md)
