---
description: "Explorer API reference for getsourcecode in the module contract."
---

# contract: getsourcecode

## Summary

Returns the sources, the ABI, and the compiler settings of a verified contract, and whether the contract is a proxy.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `contract` and `action` as `getsourcecode`.

**`address`** Address **REQUIRED**

Contract.

## Result

**`result`** object[]

Always one row.
A contract without verified sources also has `status` `1`, with an empty `SourceCode`.

- **`SourceCode`** string

  Standard JSON input of the compiler, with a second pair of braces around it.
  Remove the first and the last character, then parse the rest as JSON.
  `""` if the contract is not verified.

- **`ABI`** string

  ABI, encoded as JSON, or `Contract source code not verified`.

- **`ContractName`** string

  Name of the contract.

- **`CompilerVersion`** string

  Version of the compiler, such as `v0.8.34+commit.80d5c536`.
  Vyper versions begin with `vyper:`.

- **`CompilerType`** string

  `solc-j` or `vyper`.

- **`OptimizationUsed`** string

  `1` if the optimizer was on, otherwise `0`.

- **`Runs`** string

  Runs of the optimizer.

- **`ConstructorArguments`** string

  Always `""`.
  The arguments are at the end of `creationBytecode` in [`getcontractcreation`](./contract-getcontractcreation.md).

- **`EVMVersion`** string

  EVM version of the compiler settings, or `Default`.

- **`Library`** string

  Always `""`.

- **`ContractFileName`** string

  Source file that has the contract.

- **`LicenseType`** string

  `""` for a verified contract, otherwise `Unknown`.

- **`Proxy`** string

  `0` for no proxy, `1` for an EIP-1967 proxy, and `2` for an EIP-1167 minimal proxy.

- **`Implementation`** string

  Current implementation of a proxy, otherwise `""`.

- **`SwarmSource`** string

  Always `""`.

- **`SimilarMatch`** string

  Always `""`.

## Errors

| `status` | `message` | `result`                 | When it happens                    |
| -------- | --------- | ------------------------ | ---------------------------------- |
| `0`      | `NOTOK`   | `Invalid Address format` | `address` is missing or malformed. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=contract \
  -d action=getsourcecode \
  -d address=0x0a4351134bae6a303df5253c78447be26c9baf5f
```

Long values are shortened and end in `...`:

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "SourceCode": "{{\"language\":\"Solidity\",\"sources\":{\"contracts/HelloWorld.sol\":{\"content\":\"// SPDX-License-...",
      "ABI": "[{\"inputs\":[],\"name\":\"message\",\"outputs\":[{\"internalType\":\"string\",\"name\":\"\",\"type\":\"strin...",
      "ContractName": "HelloWorld",
      "CompilerVersion": "v0.8.34+commit.80d5c536",
      "CompilerType": "solc-j",
      "OptimizationUsed": "0",
      "Runs": "200",
      "ConstructorArguments": "",
      "EVMVersion": "Default",
      "Library": "",
      "ContractFileName": "contracts/HelloWorld.sol",
      "LicenseType": "",
      "Proxy": "0",
      "Implementation": "",
      "SwarmSource": "",
      "SimilarMatch": ""
    }
  ]
}
```
