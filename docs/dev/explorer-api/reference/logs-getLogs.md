---
description: "Explorer API reference for getLogs in the module logs."
---

# logs: getLogs

## Summary

Returns event logs by contract, topics, and block range, oldest first.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

If the index lacks blocks of the requested range, `message` says so behind `OK-` or behind the text for an empty list.
See [Notes about missing data](../README.md#notes-about-missing-data).

## Parameters

Send `module` as `logs` and `action` as `getLogs`.

**`address`** Address

Contract that emitted the logs.
Required unless `topic0` is given.

---

**`fromBlock`** integer

First block in decimal, inclusive.
The default is the first block of the chain.
`latest` also means no lower bound.

---

**`toBlock`** integer

Last block in decimal, inclusive, or `latest`.
The default is the newest indexed block.

---

**`topic0`** … **`topic3`** Hash32

Topic at this position.

---

**`topic0_1_opr`** … **`topic2_3_opr`** string

`and` or `or` between two topics, for the pairs `0_1`, `0_2`, `0_3`, `1_2`, `1_3`, and `2_3`.
The default is `and`.
Only the operator between a topic and the next given one is read, and `and` binds stronger than `or`.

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

## Result

**`result`** object[]

One row per log.
Numbers are hex, and zero is `0x`.

- **`address`** Address

  Contract that emitted the log.

- **`topics`** Hash32[]

  Indexed topics.
  Empty for an anonymous event.

- **`data`** Data

  Unindexed payload.

- **`blockNumber`** string

  Block number in hex.

- **`blockHash`** Hash32

  Block hash.

- **`timeStamp`** string

  Block time in Unix seconds, in hex.

- **`gasPrice`** string

  Price paid per gas in wei, in hex.

- **`gasUsed`** string

  Gas used by the whole transaction, in hex.

- **`logIndex`** string

  Position of the log in its block, in hex.

- **`transactionHash`** Hash32

  Transaction hash.

- **`transactionIndex`** string

  Position of the transaction in its block, in hex.

## Errors

| `status` | `message`                                                                              | `result`                                                      | When it happens                                                  |
| -------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------- |
| `0`      | `No records found`                                                                     | `[]`                                                          | Nothing matches.                                                 |
| `0`      | `NOTOK`                                                                                | `Error!`                                                      | Neither `address` nor `topic0` is given.                         |
| `0`      | `NOTOK`                                                                                | `Error! Without an address, topic0 must be in each condition` | A condition behind an `or` has no `topic0`.                      |
| `0`      | `NOTOK`                                                                                | `Error! Invalid topic0 length`                                | A topic is not `0x` and 64 hex digits. The text names the topic. |
| `0`      | `NOTOK`                                                                                | `Error! Invalid operator`                                     | An operator is neither `and` nor `or`.                           |
| `0`      | `NOTOK`                                                                                | `Error! Invalid address format`                               | `address` is not `0x` and 40 hex digits.                         |
| `0`      | `NOTOK`                                                                                | `Error! Invalid block number`                                 | A block number is not decimal.                                   |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                                                        | `page` × `offset` is above 10,000.                               |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=logs \
  -d action=getLogs \
  -d address=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4 \
  -d fromBlock=20000000 \
  -d toBlock=20010000 \
  -d topic0=0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef \
  -d page=1 \
  -d offset=1
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "address": "0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4",
      "topics": [
        "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
        "0x0000000000000000000000005adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee",
        "0x000000000000000000000000711a47c15e1de161ee2927adceb113dfd14464fa"
      ],
      "data": "0x0000000000000000000000000000000000000000000000056bc75e2d63100000",
      "blockNumber": "0x131346b",
      "blockHash": "0x409f7389525bfc4746c55293ddc34e0e948e581e28932044d7f1967408a21480",
      "timeStamp": "0x6a144163",
      "gasPrice": "0x989680",
      "gasUsed": "0x1d8a6",
      "logIndex": "0x6c",
      "transactionHash": "0xc8fd140a66f4163dfa6a0b8d3ba9897c5b0cc837532f63adf5e67c8945f262d9",
      "transactionIndex": "0x16"
    }
  ]
}
```
