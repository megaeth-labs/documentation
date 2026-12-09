---
description: "Returns the number of uncle blocks referenced by a MegaETH block selected by hash."
---

# eth_getUncleCountByBlockHash

## Summary

Queries the uncle count for a MegaETH block.
The public Mainnet endpoint returned `-32004` on December 9, 2026.

## Parameters

| Position | Name        | Type             | Required | Description                   |
| -------- | ----------- | ---------------- | -------- | ----------------------------- |
| `0`      | `blockHash` | `DATA`, 32 bytes | Yes      | Hash of the block to inspect. |

## Result

The [upgraded node](../node-upgrade.md) returns a hex-encoded zero for a known block and `null` for an unknown block.

## Comparison with Ethereum Standard JSON-RPC

### Ethereum Standard

The method returns the number of uncles referenced by the selected block.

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
| `-32602` | Method           | Invalid params       | The block hash is missing or malformed.                 |
| `-32099` | Transport/policy | Payload too large    | The request exceeds the public endpoint body limit.     |

## Examples

Endpoint: `https://mainnet.megaeth.com/rpc`

Capture date: December 9, 2026

Outcome: error

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_getUncleCountByBlockHash",
  "params": [
    "0x57804c21b747137075b29ce153b4f559345a3624273660c87e81bd57e7cbbc3d"
  ]
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32004,
    "message": "eth_getUncleCountByBlockHash is not supported on MegaETH"
  }
}
```

## Sources

- Node upgrade: [mega-reth implementation at `178574b`](https://github.com/megaeth-labs/mega-reth/blob/178574b22fed5648afa123d71d0db411c7fb76b0/crates/rpc/rpc-eth-api/src/core.rs).
- Spec: [Ethereum Execution APIs method reference](https://github.com/ethereum/execution-apis/blob/50d1e5e0b6f5a5046e45421e5c84497ab6e55e6c/docs-api/api/methods/eth_getUncleCountByBlockHash.mdx)
- Probe: MegaETH Mainnet public endpoint, December 9, 2026
