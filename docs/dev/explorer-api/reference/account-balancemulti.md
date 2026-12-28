---
description: "Explorer API reference for balancemulti in the module account."
---

# account: balancemulti

## Summary

Returns the ether balances of up to 20 accounts in wei.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request.

## Parameters

Send `module` as `account` and `action` as `balancemulti`.

**`address`** string **REQUIRED**

Up to 20 addresses, separated by commas.

---

**`tag`** string

State to read: `latest`, or a block number in hex such as `0x1312d00`.
The default is `latest`.
Other tags, such as `pending`, are refused.

## Result

**`result`** object[]

One row per address, in the order of the request.

- **`account`** Address

  Address as it was sent.

- **`balance`** string

  Balance in wei, in decimal.

## Errors

| `status` | `message` | `result`                                     | When it happens                             |
| -------- | --------- | -------------------------------------------- | ------------------------------------------- |
| `0`      | `NOTOK`   | `Error! Missing address`                     | `address` is missing.                       |
| `0`      | `NOTOK`   | `Error! Invalid address format`              | `address` is not `0x` and 40 hex digits.    |
| `0`      | `NOTOK`   | `Error! Only up to 20 addresses are allowed` | More than 20 addresses.                     |
| `0`      | `NOTOK`   | `Error! Invalid tag`                         | `tag` is neither `latest` nor a hex number. |
| `0`      | `NOTOK`   | `Error! Block N does not exist yet`          | The block in `tag` is newer than the chain. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=account \
  -d action=balancemulti \
  -d address=0x7777777777777777777777777777777777777777,0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee \
  -d tag=latest
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "account": "0x7777777777777777777777777777777777777777",
      "balance": "1300000000000000"
    },
    {
      "account": "0x5adb4b2a0c121b63eeb9ac26c8664f4da0fdbcee",
      "balance": "187107983304810735671519"
    }
  ]
}
```
