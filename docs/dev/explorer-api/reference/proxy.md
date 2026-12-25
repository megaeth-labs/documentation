---
description: "Explorer API reference for the 14 JSON-RPC methods in the module proxy."
---

# proxy

## Summary

Passes one of 14 JSON-RPC methods to a MegaETH Testnet node and returns its answer.
Use this module for clients that already call it at Etherscan.
For new code, use the [RPC endpoint](../../rpc/README.md), which has all methods.

Toward the [rate limit](../README.md#rate-limits), `eth_call` and `eth_estimateGas` count as 5 requests, and every other method counts as 1.

## Parameters

Send `module` as `proxy` and `action` as the name of the method.
The parameters of each method are named and are not a JSON array.
Numbers are hex, such as `0x1312d00`, and `tag` is a hex block number or `latest`.
The links lead to the documentation of the results.

| `action`                                                                                              | Parameters                                              | Defaults and notes                                         |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------- |
| [`eth_blockNumber`](../../rpc/reference/eth_blockNumber.md)                                           | None                                                    |                                                            |
| [`eth_call`](../../rpc/reference/eth_call.md)                                                         | `to`, `data`, `from`, `gas`, `gasPrice`, `value`, `tag` | `tag`: `latest`<br>`gas`: `0x3b9aca00`, also the maximum   |
| [`eth_estimateGas`](../../rpc/reference/eth_estimateGas.md)                                           | `to`, `data`, `from`, `gas`, `gasPrice`, `value`        | `gas`: `0x3b9aca00`, also the maximum                      |
| [`eth_gasPrice`](../../rpc/reference/eth_gasPrice.md)                                                 | None                                                    |                                                            |
| [`eth_getBlockByNumber`](../../rpc/reference/eth_getBlockByNumber.md)                                 | `tag` (required), `boolean`                             | `boolean`: `false`<br>`true` for whole transactions        |
| [`eth_getBlockTransactionCountByNumber`](../../rpc/reference/eth_getBlockTransactionCountByNumber.md) | `tag` (required)                                        |                                                            |
| [`eth_getCode`](../../rpc/reference/eth_getCode.md)                                                   | `address` (required), `tag`                             | `tag`: `latest`                                            |
| [`eth_getStorageAt`](../../rpc/reference/eth_getStorageAt.md)                                         | `address`, `position` (both required), `tag`            | `tag`: `latest`                                            |
| `eth_getTransactionByBlockNumberAndIndex`                                                             | `tag`, `index` (both required)                          |                                                            |
| [`eth_getTransactionByHash`](../../rpc/reference/eth_getTransactionByHash.md)                         | `txhash` (required)                                     |                                                            |
| [`eth_getTransactionCount`](../../rpc/reference/eth_getTransactionCount.md)                           | `address` (required), `tag`                             | `tag`: `latest`                                            |
| [`eth_getTransactionReceipt`](../../rpc/reference/eth_getTransactionReceipt.md)                       | `txhash` (required)                                     |                                                            |
| [`eth_getUncleByBlockNumberAndIndex`](../../rpc/reference/eth_getUncleByBlockNumberAndIndex.md)       | `tag`, `index`                                          | The result is always `null`, because MegaETH has no uncles |
| [`eth_sendRawTransaction`](../../rpc/reference/eth_sendRawTransaction.md)                             | `hex` (required)                                        |                                                            |

`eth_getTransactionByBlockNumberAndIndex` returns the transaction at the position `index` of the block `tag`, in the form of [`eth_getTransactionByHash`](../../rpc/reference/eth_getTransactionByHash.md).
Send a long transaction in `eth_sendRawTransaction` as a form in a `POST` request.

## Result

The answer has the form of JSON-RPC, without `status` and `message`:

- **`jsonrpc`** string

  Always `2.0`.

- **`id`** number

  Always `1`.

- **`result`** any

  Result of the method.
  Missing if the node returned an error.

- **`error`** object

  Error of the node with `code`, `message`, and sometimes `data`.
  Missing if there is a result.

## Errors

Errors of the node are in `error`, with the codes of the [RPC error reference](../../rpc/error-codes.md).
These errors have the form of the explorer API instead:

| `status` | `message` | `result`                                | When it happens                       |
| -------- | --------- | --------------------------------------- | ------------------------------------- |
| `0`      | `NOTOK`   | `Error! Missing Or invalid Action name` | The method is not in the table above. |
| `0`      | `NOTOK`   | `Error! Invalid gas`                    | `gas` is not a hex number.            |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=proxy \
  -d action=eth_blockNumber
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x248963a"
}
```

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=proxy \
  -d action=eth_getTransactionByBlockNumberAndIndex \
  -d tag=0x1312d00 \
  -d index=0x1
```

Long values are shortened and end in `...`:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "type": "0x0",
    "chainId": "0x18c7",
    "nonce": "0x62affad",
    "gasPrice": "0x0",
    "gas": "0x3d5720",
    "to": "0x6342000000000000000000000000000000000001",
    "value": "0x0",
    "input": "0x01caec1300000000000000000000000000000000000000000000000000000000000000400000000000000000...",
    "r": "0xb25180a586337088d3a18f1487e11f0c724e847999e21ca4674db4a11028ff30",
    "s": "0x2c3ed9cc90fc7a163b88d3da5c7d545db06588045e88b33b43b51963ef1bb190",
    "v": "0x31b1",
    "hash": "0x33959a41dfe58c34abcc7b570fbffe637b6d9487c982163516d474f69cd7d016",
    "blockHash": "0x52c5751ebe67f2ed34db0b12f488a6adcc3efb2347f021e40faf8b254caecf7f",
    "blockNumber": "0x1312d00",
    "transactionIndex": "0x1",
    "blockTimestamp": "0x6a1439f8",
    "from": "0xa887dcb9d5f39ef79272801d05abdf707cfbbd1d"
  }
}
```

Outcome: error of the node

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=proxy \
  -d action=eth_call \
  -d to=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4 \
  -d data=0x12345678 \
  -d tag=latest
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": 3,
    "message": "execution reverted"
  }
}
```
