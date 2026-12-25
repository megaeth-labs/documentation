---
description: "Explorer API reference for verifyproxycontract in the module contract."
---

# contract: verifyproxycontract

## Summary

Returns a GUID with which `checkproxyverification` answers whether a contract is a proxy.
The explorer finds proxies by itself, so nothing is stored.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `contract` and `action` as `verifyproxycontract`.

**`address`** Address **REQUIRED**

Proxy contract.

---

**`expectedimplementation`** Address

Implementation that the proxy must have.
The default is any.

## Result

**`result`** string

GUID.
Pass it to [`checkproxyverification`](./contract-checkproxyverification.md).

## Errors

| `status` | `message` | `result`                                | When it happens                        |
| -------- | --------- | --------------------------------------- | -------------------------------------- |
| `0`      | `NOTOK`   | `Please enter a valid contract address` | `address` is missing or malformed.     |
| `0`      | `NOTOK`   | `Error! Invalid address format`         | `expectedimplementation` is malformed. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=contract \
  -d action=verifyproxycontract \
  -d address=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "72d4db19e3ae6f8ed47b5337ab00d69685277cf4"
}
```
