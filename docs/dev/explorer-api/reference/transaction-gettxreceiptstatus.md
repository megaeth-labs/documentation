---
description: "Explorer API reference for gettxreceiptstatus in the module transaction."
---

# transaction: gettxreceiptstatus

## Summary

Returns the status in the receipt of a transaction.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `transaction` and `action` as `gettxreceiptstatus`.

**`txhash`** Hash32 **REQUIRED**

Transaction.

## Result

**`result`** object

Status of the receipt.

- **`status`** string

  `1` for success, `0` for failure, and `""` if no block has the transaction.

## Errors

| `status` | `message` | `result`                              | When it happens                         |
| -------- | --------- | ------------------------------------- | --------------------------------------- |
| `0`      | `NOTOK`   | `Error! Invalid transaction hash`     | `txhash` is not `0x` and 64 hex digits. |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter` | `txhash` is missing.                    |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=transaction \
  -d action=gettxreceiptstatus \
  -d txhash=0x7c9d47459589c67c49032fe6363e7e0bcafea259c28872b1aca99a1111a6b0fa
```

```json
{
  "status": "1",
  "message": "OK",
  "result": {
    "status": "1"
  }
}
```
