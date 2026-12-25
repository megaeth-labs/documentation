---
description: "Explorer API reference for balance in the module account."
---

# account: balance

## Summary

Returns the ether balance of one account in wei.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `account` and `action` as `balance`.

**`address`** Address **REQUIRED**

Account or contract.

---

**`tag`** string

State to read: `latest`, or a block number in hex such as `0x1312d00`.
The default is `latest`.
Other tags, such as `pending`, are refused.

## Result

**`result`** string

Balance in wei, in decimal.
An unknown account has `"0"`.

## Errors

| `status` | `message` | `result`                            | When it happens                             |
| -------- | --------- | ----------------------------------- | ------------------------------------------- |
| `0`      | `NOTOK`   | `Error! Missing address`            | `address` is missing.                       |
| `0`      | `NOTOK`   | `Error! Invalid address format`     | `address` is not `0x` and 40 hex digits.    |
| `0`      | `NOTOK`   | `Error! Invalid tag`                | `tag` is neither `latest` nor a hex number. |
| `0`      | `NOTOK`   | `Error! Block N does not exist yet` | The block in `tag` is newer than the chain. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=balance \
  -d address=0x7777777777777777777777777777777777777777 \
  -d tag=latest
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "1300000000000000"
}
```
