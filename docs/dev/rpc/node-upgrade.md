---
description: How to adapt RPC clients that connect directly to a mega-reth node upgraded from v2.3.0.
---

# RPC client migration after v2.3.0

This guide compares mega-reth `release-v2.3.0` with the [develop snapshot at `178574b`](https://github.com/megaeth-labs/mega-reth/commit/178574b22fed5648afa123d71d0db411c7fb76b0).
It applies when your provider runs that node implementation and enables the relevant RPC namespace.
For the public Mainnet endpoint, check the [method availability table](./reference/README.md).

## Recover logs after a failed poll

If `eth_getFilterChanges` hits a block-count or log-count limit, or returns `4444` for pruned receipts, the filter advances past the entire attempted range.
Retrying the same filter ID skips those logs.
Keep the last block you fully processed and backfill the gap with [`eth_getLogs`](./reference/eth_getLogs.md) before resuming normal processing.
For a limit error, split the range into smaller requests.
For `4444`, use an endpoint that retains the missing receipts.

For a filter created with `blockHash`, poll one request at a time per filter ID.
Sequential polls deliver matching logs once, while concurrent polls can return duplicates.

## Handle receipt timeouts

A direct [`eth_sendRawTransactionSync`](./reference/eth_sendRawTransactionSync.md) call returns error code `4` if the wait for a receipt expires.
Update clients that previously matched `-32003` and look up the transaction receipt by hash.
The public gateway routes synchronous submissions through a separate real-time handler.

## Decode simulations and bundle logs

In `eth_simulateV1`, inspect each call’s `error.data` for revert bytes.
A reverted call has `returnData: "0x"`.
If you skip simulated block numbers, the node inserts empty blocks and counts them toward the simulation’s block limit.

When requesting logs from `mev_simBundle`, descend through each nested `bundleLogs` array to find transaction-level `txLogs`.
Their `blockHash`, `blockNumber`, and `blockTimestamp` describe the simulation.
Use an onchain receipt to establish actual inclusion.
If a bundle has several refund entries, each percentage applies to the original refundable amount.

The public Mainnet endpoint returned `-32601` for both simulation methods on December 9, 2026.

## Select block and transaction state

- For whole blocks and receipt lists, `pending` resolves to the latest EVM block. State reads such as `eth_getBalance` and simulations such as [`eth_call`](./reference/eth_call.md) can still read streaming state. When a simulation builds a pending block, its timestamp defaults to the parent timestamp plus one second.
- To read the certified block, use [`eth_getBlockByNumber("certified", false)`](./reference/eth_getBlockByNumber.md). Only a full node running with `--block-certifier.enabled` records a certified block; other nodes (including `rpc-node`) always return `null`.
- To simulate a call immediately **before** a transaction, put `txIndex` in the options object of `debug_traceCall`.
- To read account state immediately **after** a transaction, pass `txIndex` as the second positional argument to `debug_accountAt` or `debug_accountInfoAt`. For a missing account, the first method returns `null` and the second returns zero balance, zero nonce, and empty code.
- `eth_getAccount` can read retained state beyond the proof window. It and `debug_accountAt` return an all-zero `storageRoot` for an existing account.
- `mega_getAccountInfo` with `latest` returns the account state, block height, and timestamp from the same view.

## Read and report validated progress

When reading `mega_getValidatedChain()`, read `validated` in place of `tip`.
It also replaces the removed `mega_getLastValidatedBlock` query.
The response describes the range `(anchor, validated]`.
Each endpoint is either `null` or an object containing only `blockNumber` and `blockHash` (unlike `mega_getLastValidatedBlock`, it does not include `parentHash`).

If your validator reports progress to a node running with `--rpc.accept-validated-blocks`, replace `mega_setValidatedBlocks` with `mega_setValidatedChain(anchor, validated)`.
Pass the validator’s actual trusted starting block as `anchor` and a higher validated block as `validated`, each as a block reference object.
Do not carry over a legacy genesis `first_block` when the validator started validating at a higher block, because the range `(anchor, validated]` would overstate validated progress.
Check `result.accepted` before recording a successful report.

## Update tracer and method selection

The upgraded node supports `4byteTracer` and `muxTracer` for `debug_traceBlock`, `debug_traceBlockByHash`, `debug_traceBlockByNumber`, `debug_traceTransaction`, and `debug_traceCallMany`.
Requests for `erc7562Tracer` or JavaScript tracers return `-32004` across these methods and `debug_traceCall`.
The default opcode logger returns `-32008` when estimated output exceeds the node’s response size limit.
Nested keyless deployment steps count toward that limit.
With `callTracer` or `trace_transaction`, the trace shows creation and constructor calls under `KeylessDeploy`.

Explicitly unsupported methods such as `eth_sendRawTransactionConditional`, `eth_getWork`, and `debug_executionWitness` return `-32004`, as does a disabled `eth_callAfter`.
An unregistered method returns `-32601`.
Some registered placeholders still return `-32603`.

The four uncle compatibility methods (`eth_getUncleCountByBlockHash`, `eth_getUncleCountByBlockNumber`, `eth_getUncleByBlockHashAndIndex`, and `eth_getUncleByBlockNumberAndIndex`) are restored instead of returning `-32004`.
Count queries return `"0x0"` for a known block and `null` for an unknown block; uncle-by-index queries return `null`.

[`eth_getWithdrawalProof`](./reference/eth_getWithdrawalProof.md) now returns `-32602` instead of `-32603` when queried for an address other than `L2ToL1MessagePasser` (`0x4200000000000000000000000000000000000016`), and caps requests at 1,024 storage keys (`-32602` when exceeded).

## Update node automation

- In `admin_nodeInfo` and `admin_peers`, `id` is the Keccak-256 hash of the public key, encoded as 64 hex characters without a prefix. Update stored IDs and parsers that expect a public key.
- Remove calls to `admin_pruneBefore` and `admin_getPruneCheckPoint` from pruning jobs. For clearing the transaction pool, use `txpool_clearTransactions`.
- Remove `--rollup.enable-tx-conditional` and `MEGARETH_ROLLUP_ENABLE_TX_CONDITIONAL` from node startup configuration.

## Use the additional node methods

| Task                           | Method                      | What to expect                                                                                                                                                                          |
| ------------------------------ | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Simulate a transaction bundle  | `eth_callBundle`            | Simulates the supplied transactions together.                                                                                                                                           |
| Complete a transaction request | `eth_fillTransaction`       | Fills missing transaction fields.                                                                                                                                                       |
| Inspect pending transactions   | `eth_pendingTransactions`   | Local and external pending transactions in the serving node’s pool, excluding queued and private transactions.                                                                          |
| Read storage in bulk           | `eth_getStorageValues`      | Up to 1,024 slots per request across accounts.                                                                                                                                          |
| Read fee and fork information  | `eth_baseFee`, `eth_config` | The next block’s base fee and the EIP-7910 fork configuration, respectively.                                                                                                            |
| Look up contract bytecode      | `debug_dbGet`               | Pass a 33-byte key formed from byte `0x63` followed by the code hash, as `0x`-prefixed hex or a raw 33-byte string. A missing entry returns `null` and an invalid key returns `-32602`. |

[`eth_call`](./reference/eth_call.md), [`eth_callMany`](./reference/eth_callMany.md), [`eth_createAccessList`](./reference/eth_createAccessList.md), and [`eth_estimateGas`](./reference/eth_estimateGas.md) simulate execution without debiting gas fees from the sender.
When a request omits `gas` and sets a nonzero gas price, `eth_call`, `eth_callMany`, and `eth_createAccessList` still cap gas by the sender’s balance, whereas `eth_estimateGas` omits that cap.
`eth_estimateGas` also accepts an optional fourth `blockOverrides` parameter (`eth_estimateGasWithCpuLimit` accepts it fifth, after the CPU limit).
