## Validator Node Configuration

With this configuration, the **Validator** connects **only** to your Sentry, does **not** participate in peer exchange, and does **not** accept inbound peers.

### 1. On your **Sentry**

```bash
hostname -I
kudorad tendermint show-node-id
````

This gives you the **Sentry IP** and **Sentry Node ID**.

### 2. On your **Validator**

```bash
nano .kudora/config/config.toml
````

Update the following fields:

```toml
persistent_peers = "SENTRY-NODE-ID@SENTRY-IP:26656"

max_num_inbound_peers = 0

max_num_outbound_peers = 0

unconditional_peer_ids = "SENTRY-NODE-ID"

pex = false
```

### 3. Retrieve trusted block data for State Sync
You need a trusted block height and its hash from a reliable full node to initialize State Sync.

Run the following commands on your Validator:

```bash
LATEST=$(curl -s http://<FULL_NODE_IP>:26657/status | grep -oP '"latest_block_height":"\K[0-9]+')
TRUST_HEIGHT=$((LATEST - 100))
TRUST_HASH=$(curl -s "http://<FULL_NODE_IP>:26657/block?height=${TRUST_HEIGHT}" | grep -oP '"hash":"\K[A-F0-9]+')
echo "TRUST_HEIGHT=$TRUST_HEIGHT"
echo "TRUST_HASH=$TRUST_HASH"
````

This will display something like:

```ini
TRUST_HEIGHT=1325355
TRUST_HASH=2467CA32625373DC6E9686D7C107A9CA1CC4A9AD542B31F05C361AF0E8D68774
````
---

### 4. Configure State Sync

```bash
nano .kudora/config/app.toml
````

Update the following fields:

```toml
[statesync]

enable = true

# At least 2 RPC servers are required for State Sync verification. They can be the same.
rpc_servers = "http://<FULL_NODE_IP>:26657,http://<FULL_NODE_IP>:26657"

trust_height = <TRUST_HEIGHT>

trust_hash = "<TRUST_HASH>"
````

```bash
exit
````

[➡️ Here for log handling](../Server/Logging-Configuration.md)