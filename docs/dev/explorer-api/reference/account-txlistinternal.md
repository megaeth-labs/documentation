---
description: "Explorer API reference for txlistinternal in the module account."
---

# account: txlistinternal

## Summary

Returns transfers of ether that contracts made inside of transactions, by account, by transaction, or by block range.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request with `page` and an `offset` of up to 100, otherwise as 5.

Internal transfers are indexed separately from transactions, so more blocks can be missing here than in other lists.
`message` then names them, for example `OK-Blocks before N are not indexed yet`.

If the index lacks blocks of the requested range, `message` says so behind `OK-` or behind the text for an empty list.
See [Notes about missing data](../README.md#notes-about-missing-data).

## Parameters

Send `module` as `account` and `action` as `txlistinternal`.
Give at least one of `address`, `txhash`, `startblock`, or `endblock`.

**`address`** Address

Account or contract that sent, received, or was created.
Can be combined with a block range.

---

**`txhash`** Hash32

Transaction.
If it is given, `address`, the block range, and `sort` have no effect.

---

**`startblock`** integer

First block, inclusive.
The default is the first block of the chain.

---

**`endblock`** integer

Last block, inclusive.
The default is the newest indexed block.

---

**`page`** integer

Page number, from 1.
Works only together with `offset`.

---

**`offset`** integer

Rows per page, at most 1,000.
A larger number counts as 1,000, so page 2 begins at row 1,001.
Without both `page` and `offset`, the answer has the first 1,000 rows.
`page` × `offset`, with the numbers that you send, can be at most 10,000.

---

**`sort`** string

`asc` for the oldest first, or `desc` for the newest first.
The default is `asc`.

## Result

**`result`** object[]

One row per transfer.
Calls without ether are not listed.

- **`blockNumber`** string

  Block number in decimal.

- **`timeStamp`** string

  Block time in Unix seconds.

- **`hash`** Hash32

  Transaction hash.
  Missing in answers to `txhash`.

- **`from`** Address

  Contract that sent the ether.

- **`to`** string

  Recipient, or `""` when the row creates a contract.

- **`value`** string

  Ether sent, in wei.

- **`contractAddress`** string

  Created contract, otherwise `""`.

- **`input`** string

  Always `""`.

- **`type`** string

  Kind of the call, such as `call` or `create`.
  `create` also stands for `CREATE2`.

- **`gas`** string

  Always `""`.

- **`gasUsed`** string

  Always `""`.

- **`traceId`** string

  Position in the call tree of the transaction.
  Missing in answers to `txhash`.

- **`isError`** string

  Always `0`, because only transfers that happened are listed.

- **`errCode`** string

  Always `""`.

## Errors

| `status` | `message`                                                                              | `result`                                                    | When it happens                                                      |
| -------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------- |
| `0`      | `No transactions found`                                                                | `[]`                                                        | Nothing matches.                                                     |
| `0`      | `NOTOK`                                                                                | `Error! Missing address, txhash or startblock and endblock` | No filter is given.                                                  |
| `0`      | `NOTOK`                                                                                | `Error! Internal transfers of block N are not indexed yet`  | The transaction of `txhash` is in a block that is not collected yet. |
| `0`      | `NOTOK`                                                                                | `Error! Invalid address format`                             | `address` is not `0x` and 40 hex digits.                             |
| `0`      | `NOTOK`                                                                                | `Error! Invalid transaction hash`                           | `txhash` is not `0x` and 64 hex digits.                              |
| `0`      | `NOTOK`                                                                                | `Error! Invalid block number`                               | A block number is not decimal.                                       |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                                                      | `page` × `offset` is above 10,000.                                   |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=txlistinternal \
  -d startblock=38200000 \
  -d endblock=38290000 \
  -d page=1 \
  -d offset=1 \
  -d sort=asc
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "blockNumber": "38200081",
      "timeStamp": "1797910537",
      "hash": "0x3a4f68995a5ac00ed575f1855e2b235d6eeb890a988d8bb8e531d03f184d53c1",
      "from": "0x433709009b8330fda32311df1c2afa402ed8d009",
      "to": "0xb3285f4ff18497914c69e00805b7e502b6046e0e",
      "value": "467240400000",
      "contractAddress": "",
      "input": "",
      "type": "call",
      "gas": "",
      "gasUsed": "",
      "traceId": "3",
      "isError": "0",
      "errCode": ""
    }
  ]
}
```
