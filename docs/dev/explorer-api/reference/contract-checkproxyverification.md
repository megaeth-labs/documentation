---
description: "Explorer API reference for checkproxyverification in the module contract."
---

# contract: checkproxyverification

## Summary

Returns the current implementation of a proxy.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `contract` and `action` as `checkproxyverification`.

**`guid`** string **REQUIRED**

GUID from [`verifyproxycontract`](./contract-verifyproxycontract.md).

## Result

**`result`** string

Sentence that names the proxy and its implementation.
To get the address alone, read `Implementation` from [`getsourcecode`](./contract-getsourcecode.md).

## Errors

| `status` | `message` | `result`                                                           | When it happens                                       |
| -------- | --------- | ------------------------------------------------------------------ | ----------------------------------------------------- |
| `0`      | `NOTOK`   | `This contract does not look like a proxy of EIP-1967 or EIP-1167` | No proxy of these standards.                          |
| `0`      | `NOTOK`   | `The implementation is ADDRESS, not the expected ADDRESS`          | Another implementation than `expectedimplementation`. |
| `0`      | `NOTOK`   | `Error!`                                                           | `guid` is malformed.                                  |
| `0`      | `NOTOK`   | `Missing GUID`                                                     | `guid` is missing.                                    |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=contract \
  -d action=checkproxyverification \
  -d guid=72d4db19e3ae6f8ed47b5337ab00d69685277cf4
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "The proxy's (0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4) implementation contract is found at 0x0a654ffb18906492b195665e78a5f74c11defae9 and is successfully updated."
}
```
