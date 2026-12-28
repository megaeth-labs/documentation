---
description: "Explorer API reference for tokenholderlist in the module token."
---

# token: tokenholderlist

## Summary

Returns the holders of an ERC-20 token, the largest first.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

If some holders are missing, `message` is `OK-Holders can be missing`.

## Parameters

Send `module` as `token` and `action` as `tokenholderlist`.

**`contractaddress`** Address **REQUIRED**

Token contract.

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

One row per holder.

- **`TokenHolderAddress`** Address

  Holder.

- **`TokenHolderQuantity`** string

  Balance in the smallest unit of the token.

## Errors

| `status` | `message`                                                                              | `result`                                                                      | When it happens                                                   |
| -------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `0`      | `No token holder found`                                                                | `[]`                                                                          | The contract has no known holders of an ERC-20 token.             |
| `0`      | `NOTOK`                                                                                | `Error! Holders are known only of ERC20 tokens, and this contract is an TYPE` | The contract is an NFT contract. `TYPE` is `ERC721` or `ERC1155`. |
| `0`      | `NOTOK`                                                                                | `Error! Missing or invalid parameter`                                         | `contractaddress` is missing or malformed.                        |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                                                                        | `page` × `offset` is above 10,000.                                |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=token \
  -d action=tokenholderlist \
  -d contractaddress=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4 \
  -d page=1 \
  -d offset=2
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "TokenHolderAddress": "0x23ee82329520dddfe43d8f4c624907e542a0b574",
      "TokenHolderQuantity": "100000000000000000000000000000"
    },
    {
      "TokenHolderAddress": "0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee",
      "TokenHolderQuantity": "18721000000000000000000000"
    }
  ]
}
```
