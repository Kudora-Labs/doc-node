## Scaffold Node

```bash
kudorad init "$MONIKER" --chain-id "$CHAIN_ID" --home "$NODE_HOME"
```

The following variables must be exported. You don’t need to change them.

```bash
export PINNED_COMMIT="a44ea19cbddf600fc8673b62acace42f32dd3ccf"
export BASE="https://raw.githubusercontent.com/Kudora-Labs/kud-network-mainnet/$PINNED_COMMIT"
```

```bash
curl -fsSL "$BASE/genesis.json" -o "$NODE_HOME/config/genesis.json"
```

```bash
kudorad config set client chain-id "$CHAIN_ID" --home "$NODE_HOME"
```

```bash
sudo chown -R kudora:kudora /home/kudora/.kudora
sudo chmod -R u+rwX,go-rwx /home/kudora/.kudora
```

[➡️ Here to specialize as a Full Node](../Full-Node/Node-Configuration.md)

[➡️ Here to specialize as a Sentry Node](../Sentry-Node/Node-Configuration.md)

[➡️ Here to specialize as a Validator Node](../Validator-Node/Node-Configuration.md)