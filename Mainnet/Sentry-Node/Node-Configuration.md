## Sentry Node Configuration

With this configuration, the Sentry Node will connect to your Validator securely, while hiding the Validator from external peers.

### 1. On your **Validator server**

```bash
hostname -I
kudorad tendermint show-node-id
````

This will give you the **Validator IP** and **Validator Node ID**.

---

### 2. On your **Sentry Node**

```bash
su - kudora
nano .kudora/config/config.toml
````

Update the following fields:

```toml
external_address = "SENTRY-IP:26656"

persistent_peers = "VALIDATOR-NODE-ID@VALIDATOR-IP:26656"

unconditional_peer_ids = "VALIDATOR-NODE-ID"

pex = true

private_peer_ids = "VALIDATOR-NODE-ID"
```

```bash
exit
````

[➡️ Here for log handling](../Server/Logging-Configuration.md)