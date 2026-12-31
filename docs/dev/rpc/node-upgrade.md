---
description: How to adapt RPC clients that connect directly to a mega-reth node upgraded from v2.3.0.
---

# RPC client migration after v2.3.0

This guide compares mega-reth `release-v2.3.0` with the `develop` snapshot at `178574b`.
It applies when your provider runs that node implementation and enables the relevant RPC namespace.
For the public Mainnet endpoint, check the [method availability table](./reference/README.md).

## Recover logs when polling filters

### Resume from a checkpoint

If `eth_newFilter` specifies a `fromBlock` earlier than the head at installation, the first `eth_getFilterChanges` poll starts at that head.
`eth_getFilterLogs` still queries the configured range.
To resume from an older checkpoint, install the filter first, then backfill from the next unprocessed block through the current head with [`eth_getLogs`](./reference/eth_getLogs.md).
Deduplicate overlapping results by `blockHash` and `logIndex`.

### Recover a skipped range

At `178574b`, `eth_getFilterChanges` advances past the entire attempted range if the poll exceeds the block or log count limit (`-32602`) or encounters pruned receipts (`4444`).
Retrying the same filter ID skips that interval.

- For a limit error, backfill with smaller `eth_getLogs` ranges.
- If a single block exceeds `--rpc.max-logs-per-response`, replace `fromBlock` and `toBlock` with its `blockHash` in `eth_getLogs`.
  This bypasses the log count limit.
  The response still has to fit within `--rpc.max-response-size`.
- For `4444`, backfill from an endpoint that retains the required receipts.

In the later `develop` snapshot at `6c4fce3`, the node splits long polls and can return logs for just the first part of a range.
Keep polling to read the rest, even if a partial range produced no matching logs.
A single block that exceeds the log count limit can still be skipped, as can a range with pruned receipts.

### Poll a single block by hash

For a filter installed with `blockHash`, `eth_getFilterChanges` enforces the log count limit and leaves the cursor in place on error.
Use `eth_getLogs` with the same hash to recover an oversized result.
Poll one request at a time per filter ID.
Sequential polls deliver matching logs once, while overlapping polls can return duplicates.

## Handle receipt timeouts

A direct [`eth_sendRawTransactionSync`](./reference/eth_sendRawTransactionSync.md) call returns error code `4` if the wait for a receipt expires.
Update clients that previously matched `-32003` and look up the transaction receipt by hash.
The public gateway routes synchronous submissions through a separate real-time handler.

## Update calls and gas estimates

[`eth_call`](./reference/eth_call.md), [`eth_callMany`](./reference/eth_callMany.md), [`eth_createAccessList`](./reference/eth_createAccessList.md), and [`eth_estimateGas`](./reference/eth_estimateGas.md) simulate execution without debiting gas fees from the sender.
If you omit `gas` and specify a nonzero gas price, `eth_call`, `eth_callMany`, and `eth_createAccessList` still cap gas by the sender’s balance.
`eth_estimateGas` skips that cap.

For `eth_estimateGas`, pass `blockOverrides` as the optional fourth argument.
For `eth_estimateGasWithCpuLimit`, pass them fifth, after the CPU limit.
`eth_createAccessList` limits discovery and replay to 16 passes and a shared pre-refund gas budget of twice `--rpc.gascap`.

## Decode simulations and bundle logs

The public Mainnet endpoint returned `-32601` for `eth_simulateV1` and `mev_simBundle` on December 9, 2026.

### eth_simulateV1

Match results by block number.
If a request based on block 100 simulates blocks 101 and 103, the result contains blocks 101, 102, and 103.
The empty block at `result[1]` counts toward the simulation limit and shifts the second requested block to `result[2]`.
Block numbers and timestamps must increase strictly, including across inserted blocks.
The node rejects a non-increasing number with `-38020` and a non-increasing timestamp with `-38021`.

The default for `gasPrice` or `maxFeePerGas` has changed from the block’s base fee to zero.
With `validation: true` and a positive base fee, supply a funded sender and a fee that covers the base fee.
A fee below the base fee returns `-38012`.

A nonzero `--rpc.gascap` sets one gas budget for all calls across all blocks in the request (default 5,000,000,000 gas).
The node limits each call to the remaining budget.
Check both the top-level error and individual call results.

| Outcome                                                                        | Where to look                                                                   |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| The request exceeds the block count limit or the node’s gas budget check fails | Top-level `error.code` is `-38026`.                                             |
| The gas available to a call falls below its intrinsic cost                     | Top-level `error.code` is `-38013`.                                             |
| A call runs out of gas during execution or hits another EVM halt               | The call’s `error.code` is `-32015`. Update clients that check for `-32003`.    |
| A call reverts                                                                 | Read the revert bytes from the call’s `error.data`. Its `returnData` is `"0x"`. |

Logs now include the simulated block’s `blockHash`.

### mev_simBundle

When requesting logs, descend through each nested `bundleLogs` array to find transaction-level `txLogs`.
Their `blockHash`, `blockNumber`, and `blockTimestamp` describe the simulation.
Use an onchain receipt to establish actual inclusion.
If a bundle has several refund entries, each percentage applies to the original refundable amount.

The overrides object accepts `timeout` in seconds.
Omitting it uses the 5-second default.
The node now caps larger values at 30 seconds.

## Select block and transaction state

- For whole blocks, receipt lists, [`debug_traceBlockByNumber`](./reference/debug_traceBlockByNumber.md), and `trace_block`, `pending` resolves to the latest EVM block.
  State reads such as `eth_getBalance` and simulations such as [`eth_call`](./reference/eth_call.md) can still read streaming state.
  When a simulation builds a pending block, its timestamp defaults to the parent timestamp plus one second.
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

## Choose a tracer

The upgraded node supports `4byteTracer` and `muxTracer` for `debug_traceBlock`, `debug_traceBlockByHash`, `debug_traceBlockByNumber`, `debug_traceTransaction`, and `debug_traceCallMany`.
Requests for `erc7562Tracer` or JavaScript tracers return `-32004` across these methods and `debug_traceCall`.
The default opcode logger returns `-32008` when estimated output exceeds the node’s response size limit.
Nested keyless deployment steps count toward that limit.
The node shares `--rpc.max-tracing-requests` across `debug_trace*`, `debug_replayBlock`, and transaction firewall tracing.

To inspect contract creation and constructor calls under `KeylessDeploy`, use standalone `callTracer`, `flatCallTracer`, `trace_block`, or `trace_transaction`.
The default opcode logger includes the nested execution steps.
`muxTracer` omits the nested frames even when it wraps `callTracer`, and `4byteTracer` excludes the nested calls from its counts.

On public Mainnet, the gateway permits only `callTracer`, `prestateTracer`, and the default opcode logger for block and transaction traces.
Other tracer selections return `-32602`.

## Handle method and parameter errors

Explicitly unsupported methods such as `eth_sendRawTransactionConditional`, `eth_getWork`, and `debug_executionWitness` return `-32004`, as does a disabled `eth_callAfter`.
An unregistered method returns `-32601`.
Some registered placeholders still return `-32603`.

[`eth_getWithdrawalProof`](./reference/eth_getWithdrawalProof.md) now returns `-32602` instead of `-32603` when queried for an address other than `L2ToL1MessagePasser` (`0x4200000000000000000000000000000000000016`), and caps requests at 1,024 storage keys (`-32602` when exceeded).

For [`eth_feeHistory`](./reference/eth_feeHistory.md), keep reward percentiles in nondecreasing order within 0–100 and set `newestBlock` at or below the head.
The node rejects out-of-range values with `-32602`.

The upgraded node restores four uncle compatibility methods that previously returned `-32004`.
`eth_getUncleCountByBlockHash` and `eth_getUncleCountByBlockNumber` return `"0x0"` for a known block and `null` for an unknown block.
`eth_getUncleByBlockHashAndIndex` and `eth_getUncleByBlockNumberAndIndex` return `null`.

## Update node automation

- In `admin_nodeInfo` and `admin_peers`, `id` is the Keccak-256 hash of the public key, encoded as 64 hex characters without a prefix. Update stored IDs and parsers that expect a public key.
- `admin_clearTxpool` now clears both pending and queued transactions and returns the number of transactions selected for removal.
- Remove calls to `admin_pruneBefore` and `admin_getPruneCheckPoint` from pruning jobs.
- Remove `--rollup.enable-tx-conditional` and `MEGARETH_ROLLUP_ENABLE_TX_CONDITIONAL` from node startup configuration.

## Additional node methods

| Task                           | Method                      | What to expect                                                                                                 |
| ------------------------------ | --------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Simulate a transaction bundle  | `eth_callBundle`            | Simulates the supplied transactions together.                                                                  |
| Complete a transaction request | `eth_fillTransaction`       | Fills missing transaction fields.                                                                              |
| Inspect pending transactions   | `eth_pendingTransactions`   | Local and external pending transactions in the serving node’s pool, excluding queued and private transactions. |
| Read storage in bulk           | `eth_getStorageValues`      | Up to 1,024 slots per request across accounts.                                                                 |
| Read fee and fork information  | `eth_baseFee`, `eth_config` | The next block’s base fee and the EIP-7910 fork configuration, respectively.                                   |

`debug_dbGet` previously returned `null` for every key.
To look up contract bytecode, pass `0x63` followed by the 64 hex digits of the code hash.
Hex encoding works for arbitrary hashes, including bytes that are invalid UTF-8.
A missing entry returns `null` and an invalid key returns `-32602`.
