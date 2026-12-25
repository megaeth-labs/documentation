---
description: "Explorer API reference for tokennfttx and token1155tx in the module account."
---

# account: tokennfttx, token1155tx

## Summary

Returns NFT transfers of an account, of a collection, or of an account in one collection.
`tokennfttx` lists ERC-721 transfers, and `token1155tx` lists ERC-1155 transfers.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request with `page` and an `offset` of up to 100, otherwise as 5.

If the index lacks blocks of the requested range, `message` says so behind `OK-` or behind the text for an empty list.
See [Notes about missing data](../README.md#notes-about-missing-data).

## Parameters

Send `module` as `account` and `action` as `tokennfttx` or `token1155tx`.

**`address`** Address

Sender or recipient.
Required unless `contractaddress` is given.

---

**`contractaddress`** Address

NFT contract.
Required unless `address` is given.
With both, the answer has the transfers of this collection by this account.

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

One row per transferred token ID.
The two actions have the fields in a different order.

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

  Sender of the NFT.
  The zero address for a mint.

- **`contractAddress`** Address

  NFT contract.

- **`to`** Address

  Recipient of the NFT.

- **`tokenID`** string

  Token ID in decimal.

- **`tokenValue`** string

  Amount of this token ID.
  Only in `token1155tx`.

- **`tokenName`** string

  Name of the collection, or `""`.

- **`tokenSymbol`** string

  Symbol of the collection, or `""`.

- **`tokenDecimal`** string

  Always `0`.
  Only in `tokennfttx`.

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

Outcome: success, `tokennfttx`

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=tokennfttx \
  -d address=0x286ec146f55754356af85c85ab05ba9d8dc4009c \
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
      "blockNumber": "14135453",
      "timeStamp": "1773845909",
      "hash": "0x8329eb9d7e748209ceaabb5cffbd9858fca45df5b6516e9a7069baa7ca0bbe05",
      "nonce": "67",
      "blockHash": "",
      "from": "0x0000000000000000000000000000000000000000",
      "contractAddress": "0x9501e8e4d1a739585b2d029989c1362086d81d03",
      "to": "0x286ec146f55754356af85c85ab05ba9d8dc4009c",
      "tokenID": "10000",
      "tokenName": "NextRare DOC",
      "tokenSymbol": "NRDOC",
      "tokenDecimal": "0",
      "transactionIndex": "8",
      "gas": "1606652",
      "gasPrice": "1100000",
      "gasUsed": "1499652",
      "cumulativeGasUsed": "3403763",
      "input": "deprecated",
      "methodId": "0x765e827f",
      "functionName": "",
      "confirmations": "24175989"
    }
  ]
}
```

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success, `token1155tx`

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=token1155tx \
  -d address=0x286ec146f55754356af85c85ab05ba9d8dc4009c \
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
      "blockNumber": "13088606",
      "timeStamp": "1772799062",
      "hash": "0x91acfc708776ade9be693b7341f2eb33c5558d6bff66dda750908d2fa5e71b50",
      "nonce": "8",
      "blockHash": "",
      "transactionIndex": "10",
      "gas": "415647",
      "gasPrice": "1100000",
      "gasUsed": "347239",
      "cumulativeGasUsed": "3576859",
      "input": "deprecated",
      "methodId": "0x765e827f",
      "functionName": "",
      "contractAddress": "0xd7815cefabb8cbf8d12db58f3130446fe2b85a3e",
      "from": "0x0000000000000000000000000000000000000000",
      "to": "0x286ec146f55754356af85c85ab05ba9d8dc4009c",
      "tokenID": "1",
      "tokenValue": "1",
      "tokenName": "NextRare GiftCard",
      "tokenSymbol": "",
      "confirmations": "25222838"
    }
  ]
}
```
