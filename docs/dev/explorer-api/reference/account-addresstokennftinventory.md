---
description: "Explorer API reference for addresstokennftinventory in the module account."
---

# account: addresstokennftinventory

## Summary

Returns the token IDs that an account holds in one ERC-721 collection.

Toward the [rate limit](../README.md#rate-limits), a call counts as 10 requests.

If some items are missing, `message` is `OK-NFTs can be missing`.

ERC-1155 items are not listed.

## Parameters

Send `module` as `account` and `action` as `addresstokennftinventory`.

**`address`** Address **REQUIRED**

Holder.

---

**`contractaddress`** Address **REQUIRED**

ERC-721 contract.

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

One row per item.

- **`TokenAddress`** Address

  NFT contract.

- **`TokenId`** string

  Token ID in decimal.

## Errors

| `status` | `message`                                                                              | `result`                         | When it happens                            |
| -------- | -------------------------------------------------------------------------------------- | -------------------------------- | ------------------------------------------ |
| `0`      | `No token found`                                                                       | `[]`                             | The account holds none.                    |
| `0`      | `NOTOK`                                                                                | `Error! Missing address`         | `address` is missing.                      |
| `0`      | `NOTOK`                                                                                | `Error! Invalid address format`  | `address` is not `0x` and 40 hex digits.   |
| `0`      | `NOTOK`                                                                                | `Invalid contractAddress format` | `contractaddress` is missing or malformed. |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                           | `page` × `offset` is above 10,000.         |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=addresstokennftinventory \
  -d address=0x286ec146f55754356af85c85ab05ba9d8dc4009c \
  -d contractaddress=0x9501e8e4d1a739585b2d029989c1362086d81d03 \
  -d page=1 \
  -d offset=2
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "TokenAddress": "0x9501e8e4d1a739585b2d029989c1362086d81d03",
      "TokenId": "10000"
    },
    {
      "TokenAddress": "0x9501e8e4d1a739585b2d029989c1362086d81d03",
      "TokenId": "10001"
    }
  ]
}
```
