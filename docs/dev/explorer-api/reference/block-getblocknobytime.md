---
description: "Explorer API reference for getblocknobytime in the module block."
---

# block: getblocknobytime

## Summary

Returns the number of the block that is closest to a given time.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `block` and `action` as `getblocknobytime`.

**`timestamp`** integer **REQUIRED**

Time in Unix seconds, with 10 digits.

---

**`closest`** string **REQUIRED**

`before` for the last block at or before the time, or `after` for the first block at or after it.

## Result

**`result`** string

Block number in decimal.

## Errors

| `status` | `message` | `result`                                       | When it happens                                                                                                            |
| -------- | --------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `1`      | `NOTOK`   | `Error! No closest block found`                | `closest` is missing or wrong, or there is no such block. This is the one error with `status` `1`, so check `message` too. |
| `0`      | `NOTOK`   | `Error! Invalid timestamp`                     | `timestamp` is missing or does not have 10 digits.                                                                         |
| `0`      | `NOTOK`   | `Error! Block timestamp too far in the future` | `timestamp` is later than now.                                                                                             |
| `0`      | `NOTOK`   | `Error! Blocks before N are not indexed yet`   | The closest block can be one that the index lacks.                                                                         |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=block \
  -d action=getblocknobytime \
  -d timestamp=1779712355 \
  -d closest=before
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "20001899"
}
```
