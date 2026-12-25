---
description: "Explorer API reference for tokensupply in the module stats."
---

# stats: tokensupply

## Summary

Returns the total supply of an ERC-20 token.
The same action exists in the module `token`.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

## Parameters

Send `module` as `stats` or `token` and `action` as `tokensupply`.

**`contractaddress`** Address **REQUIRED**

Token contract.

## Result

**`result`** string

Supply in the smallest unit of the token.
A contract that is no token gives `"0"`.

## Errors

| `status` | `message` | `result`                              | When it happens                            |
| -------- | --------- | ------------------------------------- | ------------------------------------------ |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter` | `contractaddress` is missing or malformed. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=stats \
  -d action=tokensupply \
  -d contractaddress=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "100031400201000000000000000000"
}
```
