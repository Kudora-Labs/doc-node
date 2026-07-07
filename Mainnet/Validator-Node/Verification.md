# Validator Verification

This page verifies the validator runtime node.

It does not assume you have already bonded the validator.

## 1. Check The Container

```bash
cd "${KUDORA_ROLE_DIR}"
docker compose ps
docker compose logs --tail 100
```

## 2. Confirm The Host Port Model

```bash
docker port kudora-validator
```

Expected:

- `26656` is bound only to the validator private interface you chose
- `26657` is bound to `127.0.0.1`

If `26656` is open on `0.0.0.0`, fix the compose file or firewall.

## 3. Confirm The Sentry Peer

```bash
docker run --rm \
  --network container:kudora-validator \
  curlimages/curl:8.8.0 \
  -fsS http://127.0.0.1:26657/net_info | grep "${KUDORA_SENTRY_NODE_ID}"
```

## 4. Confirm Sync Health

```bash
docker exec kudora-validator /usr/local/bin/kudorad status \
  --home /home/nonroot/.kudora \
  --node tcp://127.0.0.1:26657
```

Look for:

```text
"catching_up": false
```

## 5. Confirm The Local Node ID

```bash
docker exec kudora-validator /usr/local/bin/kudorad comet show-node-id \
  --home /home/nonroot/.kudora
```

## 6. If You Have Already Bonded The Validator

Only after the validator has actually joined the validator set should you expect non-zero voting power.

Run:

```bash
docker exec kudora-validator /usr/local/bin/kudorad status \
  --home /home/nonroot/.kudora \
  --node tcp://127.0.0.1:26657
```

Then look for:

```text
"voting_power":"<non-zero>"
```

If `voting_power` is `0`, that can still be normal when the node is healthy but the validator has not been bonded yet.

[➡️ Back To Mainnet Start](../README.md)
