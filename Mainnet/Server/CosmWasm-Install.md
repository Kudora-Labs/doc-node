## Install CosmWasm

After setting up your dedicated user, you need to install the **CosmWasm runtime library** required to run `kudorad`.

```bash
WASMVM_VERSION=1.5.4
curl -fsSL -o /usr/lib/libwasmvm.x86_64.so https://github.com/CosmWasm/wasmvm/releases/download/v${WASMVM_VERSION}/libwasmvm.x86_64.so
chmod 0644 /usr/lib/libwasmvm.x86_64.so
ldconfig
ldconfig -p | grep wasmvm
```

[➡️ Here for Install Kudorad](./Kudorad-Install.md)