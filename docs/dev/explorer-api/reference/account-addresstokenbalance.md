---
description: "Explorer API reference for addresstokenbalance in the module account."
---

# account: addresstokenbalance

## Summary

Returns all ERC-20 tokens that an account holds, with their balances.

Toward the [rate limit](../README.md#rate-limits), a call counts as 10 requests.

The answer covers up to 2,000 tokens of an account.
If some are missing, `message` is `OK-Tokens can be missing`.

## Parameters

Send `module` as `account` and `action` as `addresstokenbalance`.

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

One row per token.

- **`TokenAddress`** Address

  Token contract.

- **`TokenName`** string

  Name of the token.

- **`TokenSymbol`** string

  Symbol of the token.

- **`TokenQuantity`** string

  Balance in the smallest unit of the token.

- **`TokenDivisor`** string

  Decimals of the token, such as `18`.

- **`TokenPriceUSD`** string

  Always `""`.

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
  -d action=addresstokenbalance \
  -d address=0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee \
  -d page=1 \
  -d offset=2
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "TokenAddress": "0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4",
      "TokenName": "MegaUSD",
      "TokenSymbol": "USDm",
      "TokenQuantity": "18721000000000000000000000",
      "TokenDivisor": "18",
      "TokenPriceUSD": ""
    },
    {
      "TokenAddress": "0xc903c68c1d389ced76fee0349067a4295828e6c2",
      "TokenName": "MEGA",
      "TokenSymbol": "MEGA",
      "TokenQuantity": "187196000000000000000000000",
      "TokenDivisor": "18",
      "TokenPriceUSD": ""
    }
  ]
}
```
