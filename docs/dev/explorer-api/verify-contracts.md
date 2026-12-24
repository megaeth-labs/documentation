---
description: Verify smart contracts on the MegaETH Testnet explorer with Forge or Hardhat.
---

# Verify contracts

Verification publishes the sources of a deployed contract, so that the explorer and [`getsourcecode`](./reference/contract-getsourcecode.md) can show them.
Forge and Hardhat submit the sources through the [explorer API](./README.md), which takes the same requests as Etherscan.

Before you begin, deploy the contract to MegaETH Testnet.
Forge works without a key.
Hardhat stops when its key is empty, so get an [API key](./README.md#api-key) for it and put it into the environment variable `EXPLORER_API_KEY`.

{% hint style="warning" %}
Verification compares the bytecode, not the constructor arguments.
Wrong constructor arguments are not reported.
{% endhint %}

## Forge

Run the command in the project from which you deployed, after `forge build`:

```bash
forge verify-contract "$CONTRACT_ADDRESS" src/Example.sol:Example \
  --chain 6343 \
  --watch \
  --verifier custom \
  --verifier-url https://EXPLORER_API_HOST/api
```

With `--watch`, Forge waits for the result and prints `Contract successfully verified`.
To verify at the deployment, pass the last two options and `--verify` to `forge create` or `forge script`.
To use a key, add `--verifier-api-key "$EXPLORER_API_KEY"`.

With `--verifier etherscan`, Forge does not start without a key.

## Hardhat

{% tabs %}
{% tab title="Hardhat 3" %}
Add the chain to `hardhat.config.ts`, with the package `@nomicfoundation/hardhat-verify` installed:

```typescript
import { configVariable, defineConfig } from "hardhat/config";
import hardhatVerify from "@nomicfoundation/hardhat-verify";

export default defineConfig({
  plugins: [hardhatVerify],
  solidity: "0.8.28",
  networks: {
    megaethTestnet: {
      type: "http",
      chainId: 6343,
      url: "https://carrot.megaeth.com/rpc",
    },
  },
  chainDescriptors: {
    6343: {
      name: "MegaETH Testnet",
      blockExplorers: {
        etherscan: {
          name: "MegaETH Testnet Explorer",
          url: "https://EXPLORER_API_HOST",
          apiUrl: "https://EXPLORER_API_HOST/api",
        },
      },
    },
  },
  verify: {
    etherscan: { apiKey: configVariable("EXPLORER_API_KEY") },
  },
});
```

Then verify the contract, with its constructor arguments at the end:

```bash
npx hardhat verify etherscan --network megaethTestnet "$CONTRACT_ADDRESS"
```

{% endtab %}
{% tab title="Hardhat 2" %}
Add the chain to `hardhat.config.js`, with the package `@nomicfoundation/hardhat-verify` of version 2 installed:

```javascript
require("@nomicfoundation/hardhat-verify");

module.exports = {
  solidity: "0.8.28",
  networks: {
    megaethTestnet: {
      url: "https://carrot.megaeth.com/rpc",
      chainId: 6343,
    },
  },
  etherscan: {
    // Must be an object: with a single string, Hardhat ignores apiURL.
    apiKey: { megaethTestnet: process.env.EXPLORER_API_KEY },
    customChains: [
      {
        network: "megaethTestnet",
        chainId: 6343,
        urls: {
          apiURL: "https://EXPLORER_API_HOST/api",
          browserURL: "https://EXPLORER_API_HOST",
        },
      },
    ],
  },
};
```

Then verify the contract, with its constructor arguments at the end:

```bash
npx hardhat verify --network megaethTestnet "$CONTRACT_ADDRESS"
```

{% hint style="danger" %}
Do not set `apiKey` to a single string in Hardhat 2.
Hardhat then sends your key and sources to Etherscan instead of the explorer.
{% endhint %}

Hardhat 2 warns that keys per network are deprecated.
The warning is about Etherscan's own service and has no effect here.
{% endtab %}
{% endtabs %}

## Without a tool

1. Submit the standard JSON input of the compiler with [`verifysourcecode`](./reference/contract-verifysourcecode.md), which returns a GUID.
   For Vyper, send `codeformat=vyper-json`.
2. Ask [`checkverifystatus`](./reference/contract-checkverifystatus.md) with this GUID every few seconds, until `result` is no longer `Pending in queue`.

## If verification fails

| Text                                              | Cause                                                           | Fix                                                                   |
| ------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Invalid API Key`                                 | The key is not one of this API, for example a key of Etherscan. | Use an [explorer API key](./README.md#api-key), or no key with Forge. |
| `Contract source code already verified`           | Verified before.                                                | Nothing to do.                                                        |
| `Unable to locate ContractCode at ADDRESS`        | No code at this address on MegaETH Testnet.                     | Check the address and the network, then wait for the deployment.      |
| `Fail - Unable to verify. Bytecodes do not match` | Other sources or compiler settings than at the deployment.      | Use the same compiler version, optimizer runs, and EVM version.       |
| `Max rate limit reached. Please try again later`  | The queue of the compiler is full.                              | Try again after a minute.                                             |
