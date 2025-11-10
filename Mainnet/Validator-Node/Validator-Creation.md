## Validator Creation

This page explains how to create your Validator on mainnet.

```bash
su - kudora
```

The following variables must be exported. YOU MUST change `WALLET_NAME` to your own value.

```bash
export WALLET_NAME="YOUR-WALLET-NAME"
export KEYRING_BACKEND="file"
```

### 1. Recover your wallet

```bash
kudorad keys add "$WALLET_NAME" --recover --keyring-backend "$KEYRING_BACKEND" --home "$NODE_HOME"
```

### 2. Get your addresses and confirm the balance

```bash
export DELEGATOR_ADDR=$(kudorad keys show "$WALLET_NAME" -a --home "$NODE_HOME" --keyring-backend "$KEYRING_BACKEND")
export VALOPER_ADDR=$(kudorad keys show "$WALLET_NAME" --bech val -a --home "$NODE_HOME" --keyring-backend "$KEYRING_BACKEND")

kudorad q bank balances "$DELEGATOR_ADDR"
```

Ensure you have enough tokens to self-delegate and pay fees.

### 3. Get your validator consensus pubkey

You will need the consensus public key for the JSON payload below.

```bash
kudorad tendermint show-validator --home "$NODE_HOME"
```

CONSENSUS_PUBKEY_BASE64 equals the exact base64 value of the `key` field printed by the command above. Example structure:

```json
{
  "@type": "/cosmos.crypto.ed25519.PubKey",
  "key": "<CONSENSUS_PUBKEY_BASE64>"
}
```

### 4. Create the create-validator JSON

```bash
echo "$DELEGATOR_ADDR"
echo "$VALOPER_ADDR"
```

Create the file and paste the template.

```bash
mkdir kudora-configs
nano kudora-configs/create-validator.json
```

In the following configuration, **ALL VARIABLES IN UPPERCASE BETWEEN < > MUST BE REPLACED WITH YOUR OWN VALUES, AND THE < > MUST BE REMOVED.**

Paste:

```json
{
  "pubkey": {
    "@type": "/cosmos.crypto.ed25519.PubKey",
    "key": "<CONSENSUS_PUBKEY_BASE64>"
  },
  "amount": "<AMOUNT_IN_BASE_UNITS>kud",
  "moniker": "<YOUR-MONIKER-NAME>",
  "identity": "<OPTIONAL-KEYBASE-ID>",
  "website": "<OPTIONAL-WEBSITE>",
  "security": "<OPTIONAL-CONTACT>",
  "details": "<OPTIONAL-DESCRIPTION>",
  "commission-rate": "0.10",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1",
  "delegator-address": "<DELEGATOR-ADDRESS>",
  "validator-address": "<VALOPER_ADDR>"
}
```

Notes:
- `<CONSENSUS_PUBKEY_BASE64>` is the `key` from step 3.
- `<AMOUNT_IN_BASE_UNITS>` uses 18 decimals (−18 exponent). 1 KUD = 1,000,000,000,000,000,000 `kud`. Examples:
  - 1 KUD → `1000000000000000000kud`
  - 10 KUD → `10000000000000000000kud`
- `<YOUR-MONIKER-NAME>` is your node’s display name.
- `<DELEGATOR-ADDRESS>` should be set to "$DELEGATOR_ADDR".
- `<VALOPER_ADDR>` should be set to "$VALOPER_ADDR".

About commission and self-delegation parameters:
- `commission-rate`: initial commission applied to delegators (e.g. `0.10` = 10%).
- `commission-max-rate`: absolute ceiling your commission can never exceed.
- `commission-max-change-rate`: maximum commission change allowed per 24h window (e.g. `0.01` = 1%/day).
- `min-self-delegation`: minimum self-bond you must always maintain. It must be at least `1`, cannot be decreased after creation, and if your self-delegation ever falls below this value, the validator gets jailed. Choose carefully.

### 5. Broadcast the create-validator transaction

```bash
kudorad tx staking create-validator ./kudora-configs/create-validator.json \
  --from "$WALLET_NAME" \
  --home "$NODE_HOME" \
  --keyring-backend "$KEYRING_BACKEND" \
  --chain-id "$CHAIN_ID" \
  --gas auto \
  --gas-adjustment 1.3 \
  --gas-prices "$(kudorad q feemarket base-fee -o json --home "$NODE_HOME" | jq -r '.base_fee')kud" \
  -y
```

### 6. Verify your validator

List validators and check your operator address appears:

```bash
kudorad q staking validators
```

Confirm you are in the Tendermint validator set:

```bash
kudorad q tendermint-validator-set | grep $(kudorad tendermint show-address --home "$NODE_HOME")
```

Check your self-delegation:

```bash
kudorad q staking delegation "$DELEGATOR_ADDR" "$VALOPER_ADDR"
```
