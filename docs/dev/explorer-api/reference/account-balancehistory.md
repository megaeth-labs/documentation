---
description: "Explorer API reference for balancehistory in the module account."
---

# account: balancehistory

## Summary

Returns the ether balance that an account had after a given block, in wei.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `account` and `action` as `balancehistory`.

**`address`** Address **REQUIRED**

Account or contract.

---

**`blockno`** integer **REQUIRED**

Block number in decimal.
The answer is the state after this block.

## Result

**`result`** string

Balance in wei, in decimal.

## Errors

| `status` | `message` | `result`                              | When it happens                                 |
| -------- | --------- | ------------------------------------- | ----------------------------------------------- |
| `0`      | `NOTOK`   | `Error! Missing address`              | `address` is missing.                           |
| `0`      | `NOTOK`   | `Error! Invalid address format`       | `address` is not `0x` and 40 hex digits.        |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter` | `blockno` is missing.                           |
| `0`      | `NOTOK`   | `Error! Invalid block number`         | `blockno` is not decimal.                       |
| `0`      | `NOTOK`   | `Error! Block N does not exist yet`   | The block in `blockno` is newer than the chain. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=balancehistory \
  -d address=0x7777777777777777777777777777777777777777 \
  -d blockno=20000000
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "1300000000000000"
}
```
