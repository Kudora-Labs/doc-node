# Sentry Verification

Do not use this page as proof of public-mainnet readiness if the bundle validation page failed earlier.

## 1. Check The Container

```bash
cd "${KUDORA_ROLE_DIR}"
docker compose ps
docker compose logs --tail 100
```

## 2. Confirm The Public Port Model

```bash
docker port kudora-sentry
```

Expected:

- `26656` is published
- `26657` stays on `127.0.0.1`

## 3. Confirm The Chain ID

```bash
docker run --rm \
  --network container:kudora-sentry \
  curlimages/curl:8.8.0 \
  -fsS http://127.0.0.1:26657/status | grep '"network":"kudora_12000-1"'
```

## 4. Confirm That The Validator Is A Peer

```bash
docker run --rm \
  --network container:kudora-sentry \
  curlimages/curl:8.8.0 \
  -fsS http://127.0.0.1:26657/net_info | grep "${KUDORA_VALIDATOR_NODE_ID}"
```

## 5. Confirm Sync Health

```bash
docker exec kudora-sentry /usr/local/bin/kudorad status \
  --home /home/nonroot/.kudora \
  --node tcp://127.0.0.1:26657
```

Look for:

```text
"catching_up": false
```

## 6. Confirm The Local Node ID

```bash
docker exec kudora-sentry /usr/local/bin/kudorad comet show-node-id \
  --home /home/nonroot/.kudora
```

If the container is healthy, the chain ID is correct, the validator node ID appears in `net_info`, and sync finishes, your sentry is working as intended.

[➡️ Back To Mainnet Start](../README.md)
