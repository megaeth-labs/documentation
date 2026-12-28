---
description: "Explorer API reference for gasoracle in the module gastracker."
---

# gastracker: gasoracle

## Summary

Returns the current gas price in gwei.
MegaETH has one price for all transactions, so the three price levels are equal.

Toward the [rate limit](../README.md#rate-limits), a call counts as 5 requests.

## Parameters

Send `module` as `gastracker` and `action` as `gasoracle`.
There are no other parameters.

## Result

**`result`** object

Prices and recent use of gas.

- **`LastBlock`** string

  Newest block.

- **`SafeGasPrice`** string

  Gas price in gwei.

- **`ProposeGasPrice`** string

  Gas price in gwei.

- **`FastGasPrice`** string

  Gas price in gwei.

- **`suggestBaseFee`** string

  Base fee of the newest block in gwei.

- **`gasUsedRatio`** string

  Used share of the gas limit in the last five blocks, oldest first, separated by commas.

## Errors

Only the [errors that every action can return](../README.md#errors).

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

Capture date: December 23, 2026

Outcome: success

```bash
curl -sS -G https://testnet.megaeth.com/explorer/api \
  -d module=gastracker \
  -d action=gasoracle
```

```json
{
  "status": "1",
  "message": "OK",
  "result": {
    "LastBlock": "38311462",
    "SafeGasPrice": "0.001",
    "ProposeGasPrice": "0.001",
    "FastGasPrice": "0.001",
    "suggestBaseFee": "0.001",
    "gasUsedRatio": "0.000554493,0.000828323,0.000554476,0.0005544344,0.0005544542"
  }
}
```
