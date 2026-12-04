---
description: "mega_getMaxTxGasLimit JSON-RPC reference for MegaETH."
---

# mega_getMaxTxGasLimit

## Summary

Returns the effective maximum total gas limit allowed for a single transaction on the connected MegaETH network.
On MegaETH Mainnet, this currently returns `0x12a05f200` (5,000,000,000 gas, 50% of the 10,000,000,000 block gas limit).
On MegaETH Testnet, this currently returns `0x3b9aca00` (1,000,000,000 gas, 50% of the 2,000,000,000 block gas limit).

The public MegaETH HTTP endpoint (`POST /rpc`) supports this method; it is not exposed over WebSocket.
The standard, node, and gateway layers below identify behavior that differs from a generic Ethereum endpoint.

## Parameters

None.

Omit `params` or pass an empty array (`[]`).
Any non-empty or non-array `params` value returns `-32602` (`Invalid params`).

## Result

**`result`** Quantity

Effective maximum total gas limit (compute gas plus storage gas) permitted for a single transaction, encoded as a `0x`-prefixed hexadecimal `QUANTITY`.
This caps total transaction gas and is separate from MegaEVM's protocol-level `200,000,000` compute gas limit.

{% hint style="info" %}
For clients that skip `eth_estimateGas`, size transaction gas as `gas = min(mega_getMaxTxGasLimit, blockGasLimit - cumulativeGasUsed - buffer)`.
{% endhint %}

## Comparison with Ethereum Standard JSON-RPC

### Ethereum Standard

`mega_getMaxTxGasLimit` is not part of the core Ethereum execution JSON-RPC API.
It is a MegaETH extension.

### MegaETH Node Behavior

MegaEVM has no protocol-level total per-transaction gas limit (`u64::MAX`; EIP-7825 is not enabled), while enforcing a `200,000,000` protocol constant for per-transaction compute gas.
Instead, the sequencer enforces a configurable per-transaction gas cap in the transaction pool (currently 50% of the block gas limit on both Mainnet and Testnet) to leave headroom for native oracle updates and block packing.

The effective limit returned is `min(sequencer_txpool_max_tx_gas, head_block_gas_limit - 1_000_000)`, reserving 1,000,000 gas of headroom for the leading L1 deposit transaction.
Because this limit is sequencer-configured rather than a protocol constant, it can change without a hardfork.

### MegaETH Public Gateway

The public gateway exposes `mega_getMaxTxGasLimit` over HTTP only (`POST /rpc`); it is not exposed over WebSocket.
Responses are cached at the gateway for approximately 60 seconds under normal conditions, with up to 10 minutes of stale fallback if the sequencer is temporarily unavailable.
If no fresh or cached value is available from the sequencer, the gateway returns `-32603` (`Internal error`).

## Errors

The `| Scope |` column distinguishes method failures from gateway policy errors.

| Code     | Scope            | Message             | When it happens                                                                             |
| -------- | ---------------- | ------------------- | ------------------------------------------------------------------------------------------- |
| `-32602` | Request          | Invalid params      | Non-empty or non-array `params` supplied.                                                   |
| `-32603` | Method           | Internal error      | Effective limit is temporarily unavailable from the sequencer and no cached value is ready. |
| `-32005` | Transport/policy | Rate limit exceeded | The caller exceeds the public gateway's simple read budget.                                 |
| `-32099` | Transport/policy | Payload too large   | The request body exceeds the 128 KiB public endpoint limit.                                 |

See also [Error Codes](../error-codes.md).

## Examples

Endpoint: `https://mainnet.megaeth.com/rpc`

Capture date: 2026-12-04

Outcome: success

Query the current per-transaction gas limit on MegaETH Mainnet (`https://mainnet.megaeth.com/rpc`):

```bash
curl -s https://mainnet.megaeth.com/rpc \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "mega_getMaxTxGasLimit",
    "params": []
  }'
```

MegaETH Mainnet returns `0x12a05f200` (5,000,000,000 gas):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x12a05f200"
}
```

MegaETH Testnet (`https://carrot.megaeth.com/rpc`) currently returns `0x3b9aca00` (1,000,000,000 gas, 50% of Testnet's 2,000,000,000 block gas limit).

## Related pages

- [Resource Limits](../../execution/resource-limits.md) — per-transaction and per-block gas and resource ceilings.
- [Gas Model](../../execution/gas-model.md) — compute gas, storage gas, and the 200,000,000 compute gas cap.
- [Gas Estimation](../../send-tx/gas-estimation.md) — estimating gas with `eth_estimateGas` and setting manual gas limits.

## Sources

- Spec: EIP-1474 for JSON-RPC framing and error conventions; this method is a MegaETH extension.
- Code: `megaeth-labs/mega-reth#2509`
- Code: `megaeth-labs/mega-rpc#542`
- Probe: MegaETH Mainnet and Testnet public endpoints, 2026-12-04
