---
description: "Explorer API reference for dailyblkcount in the module stats."
---

# stats: dailyblkcount

## Summary

Returns the number of blocks per day.
Only days that are over and among the last 90 days are available.

Toward the [rate limit](../README.md#rate-limits), a call counts as 1 request for up to 10 days, otherwise as 5.

If days of the range are missing, `message` says how many, for example `OK-5 days are missing.
Only the last 90 days are available`.

## Parameters

Send `module` as `stats` and `action` as `dailyblkcount`.

**`startdate`** string **REQUIRED**

First day in UTC as `yyyy-mm-dd`, inclusive.

---

**`enddate`** string **REQUIRED**

Last day in UTC as `yyyy-mm-dd`, inclusive.

---

**`sort`** string

`asc` for the oldest first, or `desc` for the newest first.
The default is `asc`.

## Result

**`result`** object[]

One row per day.

- **`UTCDate`** string

  Day in UTC.

- **`unixTimeStamp`** string

  Start of the day in Unix seconds.

- **`blockCount`** number

  Blocks of the day.

- **`blockRewards_Eth`** string

  Always `""`.

## Errors

| `status` | `message`       | `result`                              | When it happens                                                    |
| -------- | --------------- | ------------------------------------- | ------------------------------------------------------------------ |
| `0`      | `No data found` | `[]`                                  | No day of the range is available.                                  |
| `0`      | `NOTOK`         | `Error! Missing or invalid parameter` | A date is missing or malformed, or `startdate` is after `enddate`. |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=stats \
  -d action=dailyblkcount \
  -d startdate=2026-12-01 \
  -d enddate=2026-12-02 \
  -d sort=asc
```

```json
{
  "status": "1",
  "message": "OK",
  "result": [
    {
      "UTCDate": "2026-12-01",
      "unixTimeStamp": "1796083200",
      "blockCount": 86400,
      "blockRewards_Eth": ""
    },
    {
      "UTCDate": "2026-12-02",
      "unixTimeStamp": "1796169600",
      "blockCount": 86400,
      "blockRewards_Eth": ""
    }
  ]
}
```
