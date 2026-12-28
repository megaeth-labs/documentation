---
description: "Explorer API reference for getblocktxnscount in the module block."
---

# block: getblocktxnscount

## Summary

Returns the number of transactions and of ERC-20 transfers in one block.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `block` and `action` as `getblocktxnscount`.

**`blockno`** integer **REQUIRED**

Block number in decimal.

## Result

**`result`** object

Counts of the block.

- **`block`** number

  Block number.

- **`txsCount`** number

  Transactions in the block.

- **`internalTxsCount`** null

  Always `null`, not counted.

- **`erc20TxsCount`** number

  ERC-20 transfer events in the block.

- **`erc721TxsCount`** null

  Always `null`, not counted.

- **`erc1155TxsCount`** null

  Always `null`, not counted.

## Errors

| `status` | `message` | `result`                                     | When it happens                                        |
| -------- | --------- | -------------------------------------------- | ------------------------------------------------------ |
| `0`      | `NOTOK`   | `Error! Invalid block number`                | `blockno` is not decimal, or the block does not exist. |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter`        | `blockno` is missing.                                  |
| `0`      | `NOTOK`   | `Error! Blocks before N are not indexed yet` | The index lacks the block.                             |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=block \
  -d action=getblocktxnscount \
  -d blockno=20000000
```

```json
{
  "status": "1",
  "message": "OK",
  "result": {
    "block": 20000000,
    "txsCount": 24,
    "internalTxsCount": null,
    "erc20TxsCount": 0,
    "erc721TxsCount": null,
    "erc1155TxsCount": null
  }
}
```
