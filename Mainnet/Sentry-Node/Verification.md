# Verification

This page explains how to verify that your **Sentry Node** is working properly:
- Is it reachable from outside (P2P)?
- Is it fully synced?
- Is it peered with your Validator?
- Are only the right ports open?

**YOU MUST change:**

```bash
export VALIDATOR_ID="YOUR-VALIDATOR-NODE-ID"
export SENTRY_IP="YOUR-SENTRY-PUBLIC-IP"
````

To get your `VALIDATOR_ID`, run this on your validator:

```bash
kudorad tendermint show-node-id
```

## 1) From Outside

### Test P2P reachability

Only P2P should be exposed:

```bash
nc -vz ${SENTRY_IP} 26656
```

**Expected:** `succeeded` → your sentry accepts P2P connections.

## 2) On the Sentry

### 2.1 Check open ports on the server

```bash
ss -lntp
```

**Expected:**

* `*:26656` (P2P) should be the **only port bound on 0.0.0.0**.
* All other services should be bound **only on 127.0.0.1**.

If you see another service bound on `*` unexpectedly → ❌ review config / firewall.

---

### 2.2 Show Sentry Node ID

```bash
kudorad tendermint show-node-id
```

**Expected:** prints your Sentry’s Node ID.

---

### 2.3 Check sync status

```bash
kudorad status | jq -r '.sync_info.catching_up'
```

**Expected:**

* `false` → Node is **fully synced**
* `true` → Node is **still syncing**

---

### 2.4 List number of peers

```bash
curl -s http://127.0.0.1:26657/net_info | jq -r '.result.n_peers'
```

**Expected:** a number ≥ 1, showing how many peers are connected.

---

### 2.5 List peer IDs

```bash
curl -s http://127.0.0.1:26657/net_info | jq -r '.result.peers[].node_info.id'
```

**Expected:** list of peer IDs connected to your Sentry.

---

### 2.6 Verify Validator presence

```bash
curl -s http://127.0.0.1:26657/net_info | jq -r --arg VID "$VALIDATOR_ID" '.result.peers[]?.node_info.id | select(.==$VID)'
```

**Expected:** prints your `VALIDATOR_ID` if your Sentry is correctly peered with your Validator.
If nothing prints → your Validator is not connected.