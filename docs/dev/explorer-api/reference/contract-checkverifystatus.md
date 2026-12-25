---
description: "Explorer API reference for checkverifystatus in the module contract."
---

# contract: checkverifystatus

## Summary

Returns the state of a verification that was submitted with [`verifysourcecode`](./contract-verifysourcecode.md).

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `contract` and `action` as `checkverifystatus`.

**`guid`** string **REQUIRED**

GUID from `verifysourcecode` or `verifyvyper`.

## Result

**`result`** string

`Pass - Verified` with `status` `1`.
Every other state has `status` `0`.

## Errors

| `status` | `message` | `result`                          | When it happens                                                                                      |
| -------- | --------- | --------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `0`      | `NOTOK`   | `Pending in queue`                | Not finished yet. Ask again after a few seconds.                                                     |
| `0`      | `NOTOK`   | `Already Verified`                | The contract was verified before.                                                                    |
| `0`      | `NOTOK`   | `Fail - Unable to verify. REASON` | The verification failed. The reason can be missing. `Bytecodes do not match` is the most common one. |
| `0`      | `NOTOK`   | `Unable to locate guid`           | No such submission.                                                                                  |
| `0`      | `NOTOK`   | `Missing GUID`                    | `guid` is missing.                                                                                   |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: unknown GUID

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=contract \
  -d action=checkverifystatus \
  -d guid=00000000-0000-4000-8000-000000000000
```

```json
{
  "status": "0",
  "message": "NOTOK",
  "result": "Unable to locate guid"
}
```

Outcome: verified

```json
{
  "status": "1",
  "message": "OK",
  "result": "Pass - Verified"
}
```
