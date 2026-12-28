---
description: "Explorer API reference for addresstokennftbalance in the module account."
---

# account: addresstokennftbalance

## Summary

Returns the NFT collections of which an account holds items, ERC-721 and ERC-1155.

Toward the [rate limit](../README.md#rate-limits), a call counts as 10 requests.

If some items are missing, `message` is `OK-NFTs can be missing`.

## Parameters

Send `module` as `account` and `action` as `addresstokennftbalance`.

**`address`** Address **REQUIRED**

Holder.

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

One row per collection.

- **`TokenAddress`** Address

  NFT contract.

- **`TokenName`** string

  Name of the collection, or `""`.

- **`TokenSymbol`** string

  Symbol of the collection, or `""`.

- **`TokenQuantity`** string

  Number of items held.

## Errors

| `status` | `message`                                                                              | `result`                        | When it happens                          |
| -------- | -------------------------------------------------------------------------------------- | ------------------------------- | ---------------------------------------- |
| `0`      | `No token found`                                                                       | `[]`                            | The account holds none.                  |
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
  -d action=addresstokennftbalance \
  -d address=0x286ec146f55754356af85c85ab05ba9d8dc4009c \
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
      "TokenName": "NextRare DOC",
      "TokenSymbol": "NRDOC",
      "TokenQuantity": "107"
    },
    {
      "TokenAddress": "0x9e91a164a4f118c95de7a45675ef16bc91f0503f",
      "TokenName": "NextRare DOC",
      "TokenSymbol": "NRDOC",
      "TokenQuantity": "230"
    }
  ]
}
```
