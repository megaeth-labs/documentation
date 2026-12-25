---
description: "Explorer API reference for getminedblocks in the module account."
---

# account: getminedblocks

## Summary

Returns blocks with the fees that their block producer received, newest first.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

If the index lacks blocks of the requested range, `message` says so behind `OK-` or behind the text for an empty list.
See [Notes about missing data](../README.md#notes-about-missing-data).

## Parameters

Send `module` as `account` and `action` as `getminedblocks`.

**`address`** Address **REQUIRED**

Block producer.
All blocks of MegaETH name `0x4200000000000000000000000000000000000011`, and every other address has an empty list.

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

One row per block, newest first.

- **`blockNumber`** string

  Block number in decimal.

- **`timeStamp`** string

  Block time in Unix seconds.

- **`blockReward`** string

  Priority fees of the block in wei, without the base fee and the L1 fee.

## Errors

| `status` | `message`                                                                              | `result`                        | When it happens                          |
| -------- | -------------------------------------------------------------------------------------- | ------------------------------- | ---------------------------------------- |
| `0`      | `No transactions found`                                                                | `[]`                            | Nothing matches.                         |
| `0`      | `NOTOK`                                                                                | `Error! Missing address`        | `address` is missing.                    |
| `0`      | `NOTOK`                                                                                | `Error! Invalid address format` | `address` is not `0x` and 40 hex digits. |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                          | `page` × `offset` is above 10,000.       |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=getminedblocks \
  -d address=0x4200000000000000000000000000000000000011 \
  -d page=1 \
  -d offset=2
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "blockNumber": "38311450",
      "timeStamp": "1798021906",
      "blockReward": "1947543600000"
    },
    {
      "blockNumber": "38311449",
      "timeStamp": "1798021905",
      "blockReward": "1916386400000"
    }
  ]
}
```
