---
description: "Explorer API reference for tokeninfo in the module token."
---

# token: tokeninfo

## Summary

Returns the name, symbol, decimals, type, and total supply of a token.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

## Parameters

Send `module` as `token` and `action` as `tokeninfo`.

**`contractaddress`** Address **REQUIRED**

Token contract.

## Result

**`result`** object[]

Always one row.

- **`contractAddress`** Address

  Token contract.

- **`tokenName`** string

  Name of the token.

- **`symbol`** string

  Symbol of the token.

- **`divisor`** string

  Decimals of the token, such as `18`.
  `0` for an NFT contract.

- **`tokenType`** string

  `ERC20`, `ERC721`, or `ERC1155`.
  An NFT contract is recognized by its ERC-165 interface.

- **`totalSupply`** string

  Supply in the smallest unit of the token, or the number of items of an ERC-721 contract.
  `""` if the contract does not tell it.

- **`blueCheckmark`**, **`description`**, **`website`**, **`email`**, **`blog`**, **`reddit`**, **`slack`**, **`facebook`**, **`twitter`**, **`bitcointalk`**, **`github`**, **`telegram`**, **`wechat`**, **`linkedin`**, **`discord`**, **`whitepaper`**, **`tokenPriceUSD`**, **`image`** string

  Always `""`.
  The explorer keeps no profile and no price of a token.

## Errors

| `status` | `message` | `result`                              | When it happens                            |
| -------- | --------- | ------------------------------------- | ------------------------------------------ |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter` | `contractaddress` is missing or malformed. |
| `0`      | `NOTOK`   | `Error! Token not found`              | The contract does not answer as a token.   |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=token \
  -d action=tokeninfo \
  -d contractaddress=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "contractAddress": "0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4",
      "tokenName": "MegaUSD",
      "symbol": "USDm",
      "divisor": "18",
      "tokenType": "ERC20",
      "totalSupply": "100031400201000000000000000000",
      "blueCheckmark": "",
      "description": "",
      "website": "",
      "email": "",
      "blog": "",
      "reddit": "",
      "slack": "",
      "facebook": "",
      "twitter": "",
      "bitcointalk": "",
      "github": "",
      "telegram": "",
      "wechat": "",
      "linkedin": "",
      "discord": "",
      "whitepaper": "",
      "tokenPriceUSD": "",
      "image": ""
    }
  ]
}
```
