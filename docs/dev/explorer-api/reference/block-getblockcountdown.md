---
description: "Explorer API reference for getblockcountdown in the module block."
---

# block: getblockcountdown

## Summary

Returns how many blocks remain until a future block, and the estimated time in seconds.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `block` and `action` as `getblockcountdown`.

**`blockno`** integer **REQUIRED**

Future block number in decimal.

## Result

**`result`** object

Countdown.

- **`CurrentBlock`** string

  Newest indexed block.

- **`CountdownBlock`** string

  Requested block.

- **`RemainingBlock`** string

  Blocks in between.

- **`EstimateTimeInSec`** string

  Estimated seconds, at one block per second.

## Errors

| `status` | `message` | `result`                           | When it happens                        |
| -------- | --------- | ---------------------------------- | -------------------------------------- |
| `0`      | `NOTOK`   | `Error!`                           | `blockno` is missing or not decimal.   |
| `0`      | `NOTOK`   | `Error! Block number already pass` | The block exists already.              |
| `0`      | `NOTOK`   | `Error! Block number too large`    | The block is more than ten years away. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=block \
  -d action=getblockcountdown \
  -d blockno=90000000
```

```json
{
  "status": "1",
  "message": "OK",
  "result": {
    "CurrentBlock": "38311453",
    "CountdownBlock": "90000000",
    "RemainingBlock": "51688547",
    "EstimateTimeInSec": "51688547.0"
  }
}
```
