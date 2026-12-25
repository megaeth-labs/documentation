---
description: "Explorer API reference for getstatus in the module transaction."
---

# transaction: getstatus

## Summary

Returns whether a transaction failed.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `transaction` and `action` as `getstatus`.

**`txhash`** Hash32 **REQUIRED**

Transaction.

## Result

**`result`** object

Outcome of the transaction.

- **`isError`** string

  `1` for a failed transaction, otherwise `0`.

- **`errDescription`** string

  Always `""`.
  To find the reason, use [`debug_traceTransaction`](../../rpc/reference/debug_traceTransaction.md).

## Errors

| `status` | `message` | `result`                              | When it happens                         |
| -------- | --------- | ------------------------------------- | --------------------------------------- |
| `0`      | `NOTOK`   | `Error! Transaction not found`        | No block has the transaction.           |
| `0`      | `NOTOK`   | `Error! Invalid transaction hash`     | `txhash` is not `0x` and 64 hex digits. |
| `0`      | `NOTOK`   | `Error! Missing or invalid parameter` | `txhash` is missing.                    |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success, for a failed transaction

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=transaction \
  -d action=getstatus \
  -d txhash=0x0956c3f303d482a4ba36bcba5cd08418a869c6ebc7a5feba114ed052d1748fe9
```

```json
{
  "status": "1",
  "message": "OK",
  "result": {
    "isError": "1",
    "errDescription": ""
  }
}
```
