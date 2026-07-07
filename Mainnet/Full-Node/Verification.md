# Full Node Verification

Do not use this page as proof of mainnet readiness if the official bundle validation step failed earlier.

## 1. Check The Container

```bash
cd "${KUDORA_ROLE_DIR}"
docker compose ps
docker compose logs --tail 100
```

## 2. Confirm The Port Bindings

```bash
docker port kudora-fullnode
```

Expected:

- `26656` is reachable from the host
- `26657`, `1317`, `9090`, `8545`, and `8546` are bound to `127.0.0.1`

## 3. Confirm The Chain ID

```bash
docker run --rm \
  --network container:kudora-fullnode \
  curlimages/curl:8.8.0 \
  -fsS http://127.0.0.1:26657/status | grep '"network":"kudora_12000-1"'
```

## 4. Confirm Sync Status

```bash
docker exec kudora-fullnode /usr/local/bin/kudorad status \
  --home /home/nonroot/.kudora \
  --node tcp://127.0.0.1:26657
```

Look for:

```text
"catching_up": false
```

If the node is still syncing, wait longer and rerun the command.

## 5. Confirm EVM JSON-RPC

```bash
docker run --rm \
  --network container:kudora-fullnode \
  curlimages/curl:8.8.0 \
  -fsS \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' \
  http://127.0.0.1:8545
```

Expected response contains:

```text
"result":"0x1d4c1"
```

## 6. Confirm The Local Node ID

```bash
docker exec kudora-fullnode /usr/local/bin/kudorad comet show-node-id \
  --home /home/nonroot/.kudora
```

If all checks pass and the node is synced, your full node runtime is healthy.

[➡️ Optional: Docker Compose With systemd](../Server/Systemctl-Configuration.md)
