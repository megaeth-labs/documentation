---
description: "Explorer API reference for txlist in the module account."
---

# account: txlist

## Summary

Returns the transactions that an account sent or received, and for a contract also the transaction that created it.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request with `page` and an `offset` of up to 100, otherwise as 5.

A contract that another contract created has no creation transaction here.
Use [`getcontractcreation`](./contract-getcontractcreation.md).

If the index lacks blocks of the requested range, `message` says so behind `OK-` or behind the text for an empty list.
See [Notes about missing data](../README.md#notes-about-missing-data).

## Parameters

Send `module` as `account` and `action` as `txlist`.

**`address`** Address **REQUIRED**

Account or contract.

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

One row per transaction.

- **`blockNumber`** string

  Block number in decimal.

- **`timeStamp`** string

  Block time in Unix seconds.

- **`hash`** Hash32

  Transaction hash.

- **`nonce`** string

  Nonce of the sender.

- **`blockHash`** string

  Always `""`.
  To get the hash, call [`eth_getBlockByNumber`](./proxy.md).

- **`transactionIndex`** string

  Position of the transaction in its block.

- **`from`** Address

  Sender.

- **`to`** string

  Recipient, or `""` when the transaction creates a contract.

- **`value`** string

  Ether sent, in wei.

- **`gas`** string

  Gas limit of the transaction.

- **`gasPrice`** string

  Price paid per gas, in wei.

- **`isError`** string

  `1` for a failed transaction, otherwise `0`.

- **`txreceipt_status`** string

  `1` for success, `0` for failure.

- **`input`** Data

  Transaction input.

- **`contractAddress`** string

  Contract that the transaction created, otherwise `""`.

- **`cumulativeGasUsed`** string

  Gas used in the block up to and including this transaction.

- **`gasUsed`** string

  Gas used by the whole transaction.

- **`confirmations`** string

  Number of indexed blocks from this one to the newest, both included.

- **`methodId`** string

  First four bytes of the transaction input, or `0x` for an empty input.

- **`functionName`** string

  Always `""`.
  Decode `methodId` with the ABI of the contract.

## Errors

| `status` | `message`                                                                              | `result`                        | When it happens                          |
| -------- | -------------------------------------------------------------------------------------- | ------------------------------- | ---------------------------------------- |
| `0`      | `No transactions found`                                                                | `[]`                            | Nothing matches.                         |
| `0`      | `NOTOK`                                                                                | `Error! Missing address filter` | `address` is missing.                    |
| `0`      | `NOTOK`                                                                                | `Error! Invalid address format` | `address` is not `0x` and 40 hex digits. |
| `0`      | `NOTOK`                                                                                | `Error! Invalid block number`   | A block number is not decimal.           |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                          | `page` × `offset` is above 10,000.       |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=txlist \
  -d address=0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee \
  -d startblock=20000000 \
  -d endblock=20010000 \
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
      "blockNumber": "20001899",
      "timeStamp": "1779712355",
      "hash": "0xa4f80c98d2c9c7a6a9e49ae55ab26f3d558456bfc5d1414d61781c81a8d464a5",
      "nonce": "2849",
      "blockHash": "",
      "transactionIndex": "13",
      "from": "0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee",
      "to": "0x711a47c15e1de161ee2927adceb113dfd14464fa",
      "value": "1000000000000000000",
      "gas": "2050000",
      "gasPrice": "10000000",
      "isError": "0",
      "txreceipt_status": "1",
      "input": "0x",
      "contractAddress": "",
      "cumulativeGasUsed": "5132488",
      "gasUsed": "60000",
      "confirmations": "18309540",
      "methodId": "0x",
      "functionName": ""
    }
  ]
}
```
