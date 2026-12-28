---
description: "Explorer API reference for getapilimit in the module getapilimit."
---

# getapilimit: getapilimit

## Summary

Returns how many requests you have left in the current minute.
Without a key, the numbers are those of your IP address.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `getapilimit` and `action` as `getapilimit`.
To ask for the limit of a key, send it in `apikey`.

## Result

**`result`** object

Limit and use of your key, or of your IP address.

- **`creditsUsed`** number

  Requests counted in this interval, with this one.

- **`creditsAvailable`** number

  Requests left in this interval.

- **`creditLimit`** number

  Requests per interval.

- **`limitInterval`** string

  `minute`.

- **`intervalExpiryTimespan`** string

  Time until the interval ends, as `hh:mm:ss`.

## Errors

Only the [errors that every action can return](../README.md#errors).

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=getapilimit \
  -d action=getapilimit \
  -d apikey=YOUR_API_KEY
```

```json
{
  "status": "1",
  "message": "OK",
  "result": {
    "creditsUsed": 73,
    "creditsAvailable": RATE_LIMIT - 73,
    "creditLimit": RATE_LIMIT,
    "limitInterval": "minute",
    "intervalExpiryTimespan": "00:00:01"
  }
}
```
