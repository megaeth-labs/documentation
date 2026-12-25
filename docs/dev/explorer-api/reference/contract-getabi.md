---
description: "Explorer API reference for getabi in the module contract."
---

# contract: getabi

## Summary

Returns the ABI of a verified contract as a JSON text.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

For a proxy, the answer is the ABI of the proxy itself.
Get the address of the implementation from [`getsourcecode`](./contract-getsourcecode.md), then ask for its ABI.

## Parameters

Send `module` as `contract` and `action` as `getabi`.

**`address`** Address **REQUIRED**

Contract.

## Result

**`result`** string

ABI, encoded as JSON.
Parse the string to get the array.

## Errors

| `status` | `message` | `result`                            | When it happens                       |
| -------- | --------- | ----------------------------------- | ------------------------------------- |
| `0`      | `NOTOK`   | `Contract source code not verified` | No verified sources for this address. |
| `0`      | `NOTOK`   | `Invalid Address format`            | `address` is missing or malformed.    |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=contract \
  -d action=getabi \
  -d address=0x0a4351134bae6a303df5253c78447be26c9baf5f
```

Long values are shortened and end in `...`:

```json
{
  "status": "1",
  "message": "OK",
  "result": "[{\"inputs\":[],\"name\":\"message\",\"outputs\":[{\"internalType\":\"string\",\"name\":\"\",\"type\":\"strin..."
}
```
