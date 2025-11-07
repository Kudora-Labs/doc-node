## Verification

This page explains how to verify that your **Validator** is correctly isolated, fully synced, peered only with your Sentry, and actually validating blocks.

```bash
sudo journalctl -u kudora-node -f -o cat
````

**YOU MUST change:**

```bash
export SENTRY_ID="YOUR-SENTRY-NODE-ID"
export VALIDATOR_IP="YOUR-VALIDATOR-PUBLIC-IP"
````

To get your `VALIDATOR_ID` and `VALIDATOR_ID`, run this on your validator and sentry respectively:

```bash
kudorad tendermint show-node-id
```

**DONT change:**

```bash
export VAL_CONS_ADDR="$(kudorad tendermint show-address)"
```

### 1. From Outside

#### Test that P2P is NOT publicly exposed

Your Validator should **not** be reachable from the internet.

```bash
nc -vz ${VALIDATOR_IP} 26656
```

**Expected:** connection **fails** (closed/timeout). If it succeeds, fix your firewall.

### 2 On the Validator

#### 2.1 Check open ports on the server

```bash
ss -lntp
```

**Expected:**

* `*:26656` (P2P) should be the **only port bound on 0.0.0.0**.
* All other services should be bound **only on 127.0.0.1**.

If you see another service bound on `*` unexpectedly → ❌ review config / firewall.

#### 2.2 Show Validator Node ID

```bash
kudorad tendermint show-node-id
```

**Expected:** prints your Validator’s Node ID.

#### 2.3 Verify peering with your Sentry

```bash
curl -s http://127.0.0.1:26657/net_info | jq -r --arg SID "$SENTRY_ID" '.result.peers[]?.node_info.id | select(.==$SID)'
```

**Expected:** prints your `SENTRY_ID`. If nothing prints → the validator is not connected to your Sentry.

#### 2.4 Check sync status

```bash
kudorad status | jq -r '.sync_info.catching_up'
```

**Expected:**

* `false` → fully synced
* `true`  → still syncing

#### 2.5 Confirm you are in the active validator set and see your voting power

```bash
kudorad status | jq -r '.validator_info.address,.validator_info.voting_power'
```

**Expected:** prints your consensus address and a **non-zero** voting power when bonded and in the active set.

```bash
kudorad q tendermint-validator-set | grep $(kudorad tendermint show-address)
```

**Expected:** your consensus address appears.

#### 2.6 Check signing activity / health

```bash
kudorad q slashing signing-info $(kudorad tendermint show-address) -o json \
| jq -r '.val_signing_info.address,.val_signing_info.start_height,.val_signing_info.index_offset,.val_signing_info.jailed_until'
```

**Expected:**

* `ADDRESS` → your validator consensus address (e.g. `kudovalcons...`)
* `START_HEIGHT` → the block height where your validator started signing
* `INDEX_OFFSET` → the number of tracked blocks since start
* `JAILED_UNTIL` → if `1970-01-01T00:00:00Z`, your validator is **not jailed** ✅

#### 2.7 Quick liveness: latest block height/time

```bash
curl -s http://127.0.0.1:26657/status | jq -r '.result.sync_info.latest_block_height,.result.sync_info.latest_block_time'
```

**Expected:** height increases over time; block time is close to current UTC time.