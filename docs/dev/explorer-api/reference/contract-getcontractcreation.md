---
description: "Explorer API reference for getcontractcreation in the module contract."
---

# contract: getcontractcreation

## Summary

Returns who created up to five contracts, in which transaction, and with which bytecode.

Toward the [rate limit](../README.md#rate-limits), a call counts as 10 requests.

## Parameters

Send `module` as `contract` and `action` as `getcontractcreation`.

**`contractaddresses`** string **REQUIRED**

Up to 5 addresses, separated by commas.

## Result

**`result`** object[]

One row per contract, in the order of the request.
Addresses without code are left out.

- **`contractAddress`** Address

  Contract.

- **`contractCreator`** string

  Sender of the transaction that created the contract, or `GENESIS`.

- **`txHash`** string

  Transaction that created the contract, or `GENESIS_` and the address.

- **`blockNumber`** string

  Block number in decimal.

- **`timestamp`** string

  Block time in Unix seconds.

- **`contractFactory`** string

  Contract that created this one, or `""` if the transaction did so directly.

- **`creationBytecode`** Data

  Bytecode that ran at the creation, with the constructor arguments at its end.

## Errors

| `status` | `message`       | `result`                                                         | When it happens                                                                                              |
| -------- | --------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `0`      | `No data found` | `null`                                                           | None of the addresses has code.                                                                              |
| `0`      | `NOTOK`         | `Missing contract addresses`                                     | `contractaddresses` is missing.                                                                              |
| `0`      | `NOTOK`         | `Invalid contract addresses`                                     | An address is malformed.                                                                                     |
| `0`      | `NOTOK`         | `Maximum 5 contract addresses per request`                       | More than 5 addresses.                                                                                       |
| `0`      | `NOTOK`         | `Error! The transaction that created ADDRESS could not be found` | The creation could not be read. One such contract fails the whole request, so ask for the others without it. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=contract \
  -d action=getcontractcreation \
  -d contractaddresses=0x0a4351134bae6a303df5253c78447be26c9baf5f
```

Long values are shortened and end in `...`:

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "contractAddress": "0x0a4351134bae6a303df5253c78447be26c9baf5f",
      "contractCreator": "0x2262d74884d0806cc02299c2c5e473c5c7d38a31",
      "txHash": "0xd2947361063cde94fa48c048dc78245061abc194eab64603c947f4c560377737",
      "blockNumber": "37852254",
      "timestamp": "1797562710",
      "contractFactory": "",
      "creationBytecode": "0x60806040526040518060400160405280600b81526020017f48656c6c6f20576f726c64000000000000000000..."
    }
  ]
}
```
