## Validator Node Configuration

With this configuration, the **Validator** connects **only** to your Sentry, does **not** participate in peer exchange, and does **not** accept inbound peers.

### 1. On your **Sentry server**, run:
```bash
hostname -I
kudorad tendermint show-node-id
````

This gives you the **Sentry IP** and **Sentry Node ID**.

---

### 2. On your **Validator**, edit the file:

`~/.kudora/config/config.toml`

Update the following fields:

```toml
persistent_peers = "SENTRY-NODE-ID@SENTRY-IP:26656"

unconditional_peer_ids = "SENTRY-NODE-ID"

pex = false

max_num_inbound_peers = 0

max_num_outbound_peers = 0
```

[➡️ Here to start the Validator Node](../Server/Systemctl-Configuration.md)