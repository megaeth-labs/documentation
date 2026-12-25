---
description: "Explorer API reference for topholders in the module token."
---

# token: topholders

## Summary

Returns the largest holders of an ERC-20 token, and whether each is a contract.

Toward the [rate limit](../README.md#rate-limits), a call counts as 10 requests.

If some holders are missing, `message` is `OK-Holders can be missing`.

## Parameters

Send `module` as `token` and `action` as `topholders`.

**`contractaddress`** Address **REQUIRED**

Token contract.

---

**`offset`** integer

Number of holders, at most 1,000.
The default is 1,000.

## Result

**`result`** object[]

One row per holder, the largest first.

- **`TokenHolderAddress`** Address

  Holder.

- **`TokenHolderQuantity`** string

  Balance in whole tokens, with the decimals applied.
  [`tokenholderlist`](./token-tokenholderlist.md) has the smallest unit instead.

- **`TokenHolderAddressType`** string

  `C` for an address with code, `E` for one without.

## Errors

| `status` | `message`                                                                              | `result`                                                                      | When it happens                                                   |
| -------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `0`      | `No token holder found`                                                                | `[]`                                                                          | The contract has no known holders of an ERC-20 token.             |
| `0`      | `NOTOK`                                                                                | `Error! Holders are known only of ERC20 tokens, and this contract is an TYPE` | The contract is an NFT contract. `TYPE` is `ERC721` or `ERC1155`. |
| `0`      | `NOTOK`                                                                                | `Error! Missing or invalid parameter`                                         | `contractaddress` is missing or malformed.                        |
| `0`      | `NOTOK`                                                                                | `Error! Token not found`                                                      | The contract does not answer as a token.                          |
| `0`      | `Result window is too large, PageNo x Offset size must be less than or equal to 10000` | `null`                                                                        | `offset` is above 10,000.                                         |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=token \
  -d action=topholders \
  -d contractaddress=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4 \
  -d offset=2
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "TokenHolderAddress": "0x23ee82329520dddfe43d8f4c624907e542a0b574",
      "TokenHolderQuantity": "100000000000",
      "TokenHolderAddressType": "C"
    },
    {
      "TokenHolderAddress": "0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee",
      "TokenHolderQuantity": "18721000",
      "TokenHolderAddressType": "E"
    }
  ]
}
```
