---
description: "Explorer API reference for tokensupplyhistory in the module stats."
---

# stats: tokensupplyhistory

## Summary

Returns the total supply that an ERC-20 token had after a given block.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

## Parameters

Send `module` as `stats` and `action` as `tokensupplyhistory`.

**`contractaddress`** Address **REQUIRED**

Token contract.

---

**`blockno`** integer **REQUIRED**

Block number in decimal.
The answer is the state after this block.

## Result

**`result`** string

Supply in the smallest unit of the token.
A contract that was no token at that block gives `"0"`.

## Errors

| `status` | `message` | `result`                              | When it happens                                                     |
| -------- | --------- | ------------------------------------- | ------------------------------------------------------------------- |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter` | `contractaddress` is missing or malformed, or `blockno` is missing. |
| `0`      | `NOTOK`   | `Error! Invalid block number`         | `blockno` is not decimal.                                           |
| `0`      | `NOTOK`   | `Error! Block N does not exist yet`   | The block in `blockno` is newer than the chain.                     |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=stats \
  -d action=tokensupplyhistory \
  -d contractaddress=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4 \
  -d blockno=20000000
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "30200201000000000000000000"
}
```
