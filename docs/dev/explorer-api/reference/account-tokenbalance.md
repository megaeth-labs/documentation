---
description: "Explorer API reference for tokenbalance in the module account."
---

# account: tokenbalance

## Summary

Returns the ERC-20 balance of one account in one token.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

## Parameters

Send `module` as `account` and `action` as `tokenbalance`.

**`address`** Address **REQUIRED**

Holder.

---

**`contractaddress`** Address **REQUIRED**

Token contract.

---

**`tag`** string

State to read: `latest`, or a block number in hex such as `0x1312d00`.
The default is `latest`.
Other tags, such as `pending`, are refused.

## Result

**`result`** string

Balance in the smallest unit of the token.
For an ERC-721 contract, this is the number of items.
A contract that is no token gives `"0"`.

## Errors

| `status` | `message` | `result`                            | When it happens                             |
| -------- | --------- | ----------------------------------- | ------------------------------------------- |
| `0`      | `NOTOK`   | `Error! Missing address`            | `address` is missing.                       |
| `0`      | `NOTOK`   | `Error! Invalid address format`     | `address` is not `0x` and 40 hex digits.    |
| `0`      | `NOTOK`   | `Invalid contractAddress format`    | `contractaddress` is missing or malformed.  |
| `0`      | `NOTOK`   | `Error! Invalid tag`                | `tag` is neither `latest` nor a hex number. |
| `0`      | `NOTOK`   | `Error! Block N does not exist yet` | The block in `tag` is newer than the chain. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=tokenbalance \
  -d address=0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee \
  -d contractaddress=0x72d4db19e3ae6f8ed47b5337ab00d69685277cf4 \
  -d tag=latest
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "18721000000000000000000000"
}
```
