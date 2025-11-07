## Node Environment Configuration

```bash
su - kudora
````

The following variables must be exported. You don’t need to change them.

```bash
export NODE_HOME="$HOME/.kudora"
export CHAIN_ID="kudora_12000-1"
````

Now set your node’s **moniker** — **YOU MUST change `YOUR-MONIKER-NAME`** to your own value.
The moniker is simply the name you give to your node. It is how your validator will appear on the network and in explorers.

```bash
export MONIKER="YOUR-MONIKER-NAME"
```

[➡️ Here to scaffold your Node](./Scaffold-Node.md)