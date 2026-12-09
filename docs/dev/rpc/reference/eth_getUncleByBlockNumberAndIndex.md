---
description: "Returns an uncle block by parent block number and uncle index."
---

# eth_getUncleByBlockNumberAndIndex

## Summary

Looks up an uncle by block and index.
The public Mainnet endpoint returned `-32004` on December 9, 2026.

## Parameters

| Position | Name    | Type                    | Required | Description                                                              |
| -------- | ------- | ----------------------- | -------- | ------------------------------------------------------------------------ |
| `0`      | `block` | `QUANTITY` or block tag | Yes      | Block number or `latest`, `safe`, `finalized`, `earliest`, or `pending`. |
| `1`      | `index` | `QUANTITY`              | Yes      | Zero-based uncle index.                                                  |

## Result

The [upgraded node](../node-upgrade.md) returns `null` for every index because MegaETH blocks contain no uncles.

## Comparison with Ethereum Standard JSON-RPC

### Ethereum Standard

The method returns the uncle header at the selected index as a block object without transactions.

### MegaETH Node Behavior

MegaETH blocks form a single chain without uncles.
The upgraded node implements this method for Ethereum client compatibility.

### MegaETH Public Gateway

The Mainnet endpoint rejected the example below with `-32004` on December 9, 2026.

## Errors

The `| Scope |` column distinguishes method failures from gateway policy errors.

| Code     | Scope            | Message              | When it happens                                         |
| -------- | ---------------- | -------------------- | ------------------------------------------------------- |
| `-32004` | Public Mainnet   | Method not supported | The serving endpoint rejects this compatibility method. |
| `-32602` | Method           | Invalid params       | The block selector or index is missing or malformed.    |
| `-32099` | Transport/policy | Payload too large    | The request exceeds the public endpoint body limit.     |

## Examples

Endpoint: `https://mainnet.megaeth.com/rpc`

Capture date: December 9, 2026

Outcome: error

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_getUncleByBlockNumberAndIndex",
  "params": ["0x1", "0x0"]
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32004,
    "message": "eth_getUncleByBlockNumberAndIndex is not supported on MegaETH"
  }
}
```

## Sources

- Node upgrade: [mega-reth implementation at `178574b`](https://github.com/megaeth-labs/mega-reth/blob/178574b22fed5648afa123d71d0db411c7fb76b0/crates/rpc/rpc-eth-api/src/core.rs).
- Probe: MegaETH Mainnet public endpoint, December 9, 2026
