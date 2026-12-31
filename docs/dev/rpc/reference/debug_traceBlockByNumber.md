---
description: "Replays every transaction in a MegaETH block selected by number and returns execution traces."
---

# debug_traceBlockByNumber

## Summary

Replays a block selected by number or tag and returns one execution trace per transaction.
The public MegaETH endpoint supports this standard debug method.

## Parameters

| Position | Name          | Type                    | Required                  | Description                                                                                                            |
| -------- | ------------- | ----------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `0`      | `block`       | `QUANTITY` or block tag | Yes                       | Block number or `latest`, `safe`, `finalized`, or `earliest`. Direct calls to the upgraded node also accept `pending`. |
| `1`      | `traceConfig` | object                  | Yes on the public gateway | Tracer selection and tracer-specific options. Use `{}` for the opcode tracer.                                          |

Common `traceConfig` fields include `tracer`, `tracerConfig`, and `timeout`.

## Result

The result is an array ordered by transaction index.
Each entry contains `txHash` and either `result` or `error`; the shape of `result` depends on the selected tracer.

## Comparison with Ethereum Standard JSON-RPC

### Ethereum Standard

The method replays all transactions in the selected block against its parent state.
The genesis block cannot be replayed because it has no parent state.

### MegaETH Node Behavior

The [upgraded node](../node-upgrade.md) resolves `pending` to the latest EVM block.
Block traces include system transactions when present.

`4byteTracer` returns selector counts and `muxTracer` returns results keyed by tracer name.
Standalone `callTracer` and `flatCallTracer` include contract creation and constructor calls under `KeylessDeploy`.
The default opcode logger includes the nested execution steps.
`muxTracer` omits the nested frames even when it wraps `callTracer`, and `4byteTracer` excludes those calls from its counts.

### MegaETH Public Gateway

The public gateway streams trace responses and requires two positional parameters.
Use `{"tracer":"callTracer"}`, `{"tracer":"prestateTracer"}`, or `{}` for the default opcode logger.
The public gateway rejects other tracers, including `4byteTracer` and `muxTracer`, with `-32602`.
The public Mainnet endpoint also returned `-32602` for `pending` on December 24, 2026.

## Errors

The `| Scope |` column distinguishes method failures from gateway policy errors.

| Code     | Scope            | Message            | When it happens                                                                                              |
| -------- | ---------------- | ------------------ | ------------------------------------------------------------------------------------------------------------ |
| `-32602` | Method           | Invalid params     | Either positional parameter is missing or malformed.                                                         |
| `-32602` | Public gateway   | Invalid params     | The gateway rejects the selected tracer or the `pending` tag.                                                |
| `-32004` | Upgraded node    | Unsupported tracer | The request selects `erc7562Tracer` or a JavaScript tracer.                                                  |
| `-32008` | Upgraded node    | Trace too large    | Estimated opcode logger output exceeds `--rpc.max-response-size`, including nested keyless deployment steps. |
| `-32000` | Method           | Server error       | The block or parent state is unavailable, a timeout occurs, or tracing fails.                                |
| `-32099` | Transport/policy | Payload too large  | The request exceeds the public endpoint body limit.                                                          |

## Examples

Endpoint: `https://mainnet.megaeth.com/rpc`

Capture date: July 24, 2026

Outcome: success

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "debug_traceBlockByNumber",
  "params": ["0x1", { "tracer": "callTracer" }]
}
```

The nested call frame is abbreviated below.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "txHash": "0xecc262f36652019b75f4cb7315ff19f430fc92efd5a8048948400407d55fd904",
      "result": {
        "from": "0xdeaddeaddeaddeaddeaddeaddeaddeaddead0001",
        "to": "0x4200000000000000000000000000000000000015",
        "gasUsed": "0xb9d56c",
        "type": "CALL"
      }
    }
  ]
}
```

## Sources

- Gateway tracer validation: `git@github.com:megaeth-labs/mega-rpc.git @ 5d5bda67660bdd29d429ad2e0b5596c768186a70: snippets/snippet.js`
- Keyless deployment traces: `git@github.com:megaeth-labs/mega-reth.git @ 178574b22fed5648afa123d71d0db411c7fb76b0: crates/megaeth/rpc/src/sandbox_trace.rs`
- Probe: MegaETH Mainnet public endpoint, December 24, 2026 (tracer validation and `pending`).
- Node upgrade: `git@github.com:megaeth-labs/mega-reth.git @ 178574b22fed5648afa123d71d0db411c7fb76b0: crates/megaeth/rpc/src/debug.rs`
- Spec: [Ethereum Execution APIs, `src/debug/trace.yaml`](https://github.com/ethereum/execution-apis/blob/50d1e5e0b6f5a5046e45421e5c84497ab6e55e6c/src/debug/trace.yaml)
- Probe: MegaETH Mainnet public endpoint, July 24, 2026
