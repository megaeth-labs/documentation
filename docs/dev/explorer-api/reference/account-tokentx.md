---
description: "Explorer API reference for tokentx in the module account."
---

# account: tokentx

## Summary

Returns ERC-20 transfers of an account, of a token, or of an account in one token.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request with `page` and an `offset` of up to 100, otherwise as 5.

If the index lacks blocks of the requested range, `message` says so behind `OK-` or behind the text for an empty list.
See [Notes about missing data](../README.md#notes-about-missing-data).

## Parameters

Send `module` as `account` and `action` as `tokentx`.

**`address`** Address

Sender or recipient.
Required unless `contractaddress` is given.

---

**`contractaddress`** Address

Token contract.
Required unless `address` is given.
With both, the answer has the transfers of this token by this account.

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

One row per transfer event.
A transaction with several transfers has several rows.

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

- **`from`** Address

  Sender of the tokens.

- **`contractAddress`** Address

  Token contract.

- **`to`** Address

  Recipient of the tokens.

- **`value`** string

  Amount in the smallest unit of the token.

- **`tokenName`** string

  Name of the token.

- **`tokenSymbol`** string

  Symbol of the token.

- **`tokenDecimal`** string

  Decimals of the token.
  `0` if the token has none, and `""` if they could not be read.

- **`transactionIndex`** string

  Position of the transaction in its block.

- **`gas`** string

  Gas limit of the transaction.

- **`gasPrice`** string

  Price paid per gas, in wei.

- **`gasUsed`** string

  Gas used by the whole transaction.

- **`cumulativeGasUsed`** string

  Gas used in the block up to and including this transaction.

- **`input`** string

  Always `deprecated`.
  To get the input, call [`eth_getTransactionByHash`](./proxy.md).

- **`methodId`** string

  First four bytes of the transaction input, or `0x` for an empty input.

- **`functionName`** string

  Always `""`.
  Decode `methodId` with the ABI of the contract.

- **`confirmations`** string

  Number of indexed blocks from this one to the newest, both included.

- **`statusRep`** string

  Always `0`.

## Errors

| `status` | `message`                                                                              | `result`                                     | When it happens                                   |
| -------- | -------------------------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------- |
| `0`      | `No transactions found`                                                                | `[]`                                         | Nothing matches.                                  |
| `0`      | `NOTOK`                                                                                | `Error! Missing address or contract address` | Neither `address` nor `contractaddress` is given. |
| `0`      | `NOTOK`                                                                                | `Error! Invalid address format`              | `address` is not `0x` and 40 hex digits.          |
| `0`      | `NOTOK`                                                                                | `Invalid contractAddress format`             | `contractaddress` is malformed.                   |
| `0`      | `NOTOK`                                                                                | `Error! Invalid block number`                | A block number is not decimal.                    |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                                       | `page` × `offset` is above 10,000.                |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=tokentx \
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
      "hash": "0xc8fd140a66f4163dfa6a0b8d3ba9897c5b0cc837532f63adf5e67c8945f262d9",
      "nonce": "2850",
      "blockHash": "",
      "from": "0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee",
      "contractAddress": "0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4",
      "to": "0x711a47c15e1de161ee2927adceb113dfd14464fa",
      "value": "100000000000000000000",
      "tokenName": "MegaUSD",
      "tokenSymbol": "USDm",
      "tokenDecimal": "18",
      "transactionIndex": "22",
      "gas": "2050000",
      "gasPrice": "10000000",
      "gasUsed": "120998",
      "cumulativeGasUsed": "7508127",
      "input": "deprecated",
      "methodId": "0xa9059cbb",
      "functionName": "",
      "confirmations": "18309543",
      "statusRep": "0"
    }
  ]
}
```
