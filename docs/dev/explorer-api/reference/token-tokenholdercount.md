---
description: "Explorer API reference for tokenholdercount in the module token."
---

# token: tokenholdercount

## Summary

Returns the number of holders of an ERC-20 token.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

## Parameters

Send `module` as `token` and `action` as `tokenholdercount`.

**`contractaddress`** Address **REQUIRED**

Token contract.

## Result

**`result`** string

Number of holders in decimal.
`"0"` for a contract that is no token.

## Errors

| `status` | `message` | `result`                                                                      | When it happens                                                   |
| -------- | --------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `0`      | `NOTOK`   | `Error! The number of holders is not known yet`                               | The holders are still being counted. Try again later.             |
| `0`      | `NOTOK`   | `Error! Holders are known only of ERC20 tokens, and this contract is an TYPE` | The contract is an NFT contract. `TYPE` is `ERC721` or `ERC1155`. |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter`                                         | `contractaddress` is missing or malformed.                        |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=token \
  -d action=tokenholdercount \
  -d contractaddress=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "4338"
}
```
