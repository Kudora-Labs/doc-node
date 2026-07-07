# Official Mainnet Bundle Validation

This is the most important page in the guide.

Do not start any Kudora mainnet role until this validation passes locally.

## 1. Clone The Official Network Bundle

```bash
rm -rf "${KUDORA_NETWORK_DIR}"
git clone "${KUDORA_NETWORK_REPO}" "${KUDORA_NETWORK_DIR}"
```

The guide expects at least these files:

- `${KUDORA_NETWORK_DIR}/genesis.json`
- `${KUDORA_NETWORK_DIR}/genesis.sha256`
- `${KUDORA_NETWORK_DIR}/seeds.json` or `${KUDORA_NETWORK_DIR}/peers.json`

## 2. Initialize A Clean Docker Home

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

docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  config set client chain-id "${KUDORA_CHAIN_ID}" \
  --home /home/nonroot/.kudora
```

## 3. Verify The Published Genesis Hash

```bash
set -- $(docker run --rm -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora:ro" busybox sha256sum /home/nonroot/.kudora/config/genesis.json)
export ACTUAL_GENESIS_HASH="$1"
export EXPECTED_GENESIS_HASH="$(tr -d '\n' < "${KUDORA_NETWORK_DIR}/genesis.sha256")"
export GENESIS_HASH="${EXPECTED_GENESIS_HASH}"

printf 'expected genesis sha256: %s\n' "${EXPECTED_GENESIS_HASH}"
printf 'actual   genesis sha256: %s\n' "${ACTUAL_GENESIS_HASH}"

[ "${ACTUAL_GENESIS_HASH}" = "${EXPECTED_GENESIS_HASH}" ]
```

Do not continue if the hashes differ.

## 4. Validate The Genesis Against The Release Runtime

```bash
docker run --rm \
  --platform "${DOCKER_DEFAULT_PLATFORM:-linux/amd64}" \
  -v "${KUDORA_HOME_VOLUME}:/home/nonroot/.kudora" \
  "${KUDORA_IMAGE}" \
  genesis validate \
  --home /home/nonroot/.kudora
```

## 5. Check That The Peer Bundle Is Not Empty

```bash
test -s "${KUDORA_NETWORK_DIR}/seeds.json" || test -s "${KUDORA_NETWORK_DIR}/peers.json"
```

If both files are empty, stop here and request the approved public peer list from Kudora.

## Stop Conditions

Stop immediately if any of the following happen:

- `genesis validate` fails
- the genesis hash does not match
- both peer files are empty
- the chain ID is not `kudora_12000-1`

## Known Public-Bundle Failure Pattern

If `kudorad genesis validate` exits non-zero, even with a panic instead of a clean validation error, stop there.

That means the public mainnet bundle you downloaded does not match the current Kudora release baseline.
Do not start a node from that bundle.

As of `2026-07-07`, this validation gate is still required because the public bundle may not yet be aligned with:

- the current ERC20 genesis schema, including removal of stale fields such as `dynamic_precompiles`
- the current `x/integrity` genesis requirement
- the current `akud` runtime baseline
- the current conservative Wasm defaults
- a non-empty public peer bundle

## When This Page Passes

If all checks pass:

- keep `GENESIS_HASH` in your shell
- keep the network repo on disk
- continue to the role page for this server

[➡️ Full Node](../Full-Node/Node-Configuration.md)

[➡️ Sentry Node](../Sentry-Node/Node-Configuration.md)

[➡️ Validator Node](../Validator-Node/Node-Configuration.md)
