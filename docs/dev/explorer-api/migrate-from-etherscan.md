---
description: Move a client of Etherscan's API to the MegaETH Testnet explorer API — host, key, differences, and unsupported actions.
---

# Move from Etherscan

The [explorer API](./README.md) takes the same modules, actions, and parameters as Etherscan's API for MegaETH Testnet.

## Change the host

| Setting | Etherscan                                      | Explorer API                                                                                              |
| ------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| API V2  | `https://api.etherscan.io/v2/api?chainid=6343` | <code class="expression">space.vars.testnet_explorer</code>`/v2/api?chainid=6343`                         |
| API V1  | A host per network, with `/api`                | <code class="expression">space.vars.testnet_explorer</code>`/api`                                         |
| Key     | Your Etherscan key                             | None, or an [explorer API key](./README.md#api-key) for a higher limit.<br>A key of Etherscan is refused. |

Remove your Etherscan key from the client, or replace it.

To test the new host, ask for your limit:

```bash
curl -sS -G https://testnet.megaeth.com/explorer/v2/api \
  -d chainid=6343 \
  -d module=getapilimit \
  -d action=getapilimit
```

For Forge and Hardhat, see [Verify contracts](./verify-contracts.md).

## What differs

**Requests and errors**

- Only `chainid=6343` is served.
- A key is optional.
- Limits are per minute, and [some actions count as several requests](./README.md#rate-limits).
- `message` can be `OK-` with a note when data is missing.
  See [Notes about missing data](./README.md#notes-about-missing-data).
- After a timeout, `result` has the text of the error instead of `null`.
- Etherscan's PRO actions, such as `balancehistory` and `tokenholderlist`, need no other plan.
- The parameters `from`, `to`, and `fromto_opr` of Etherscan's advanced filters are ignored in the lists of transactions and transfers.
  Send `address`, then filter the rows yourself.
- `getLogs` without `address` needs `topic0`.
  Other topics alone are not enough.

**Fields without a value**

- `functionName` in lists of transactions and transfers is `""`.
- `ConstructorArguments`, `Library`, `LicenseType`, `SwarmSource`, and `SimilarMatch` in `getsourcecode` are `""` for a verified contract.
- Prices of tokens, and the website, description, and social links in `tokeninfo`, are `""`.
- `internalTxsCount`, `erc721TxsCount`, and `erc1155TxsCount` in `getblocktxnscount` are `null`.
- `errDescription` in `getstatus` and `blockRewards_Eth` in `dailyblkcount` are `""`.

**Results**

- `txlistinternal` lists only calls that moved ether and contract creations.
  `gas`, `gasUsed`, and `input` are `""`, and `CREATE2` has the type `create`.
- `addresstokennftbalance` also lists ERC-1155 collections.
- `tokenholderlist`, `tokenholdercount`, and `topholders` return an error for NFT contracts.
- `gasoracle` has the same price at all three levels, because MegaETH has one gas price.
- `getsourcecode` always returns `SourceCode` as a standard JSON input, also for a contract that was submitted as one file.
- `verifysourcecode` does not check constructor arguments.
- Daily statistics cover the last 90 days that are over.
- Transactions in `proxy` have the additional field `blockTimestamp`.

## What is not supported

These requests return `Error! Missing Or invalid Module name (#2)` or `Error! Missing Or invalid Action name`:

- Ether supply and price: `ethsupply`, `ethsupply2`, `ethprice`, `ethdailyprice`
- Fees and gas: `dailytxnfee`, `dailyavggasprice`, `gasestimate`
- Block rewards and uncles: `getblockreward`, `dailyblockrewards`, `dailyuncleblkcount`
- Network statistics: `dailynewaddress`, `dailyensregister`, `dailyavgblocksize`, `dailyavghashrate`, `dailyavgnetdifficulty`, `chainsize`, `nodecount`, `nodecounthistory`
- Accounts: `fundedby`, `txsBeaconWithdrawal`
- Deposits and withdrawals between L1 and L2: `getdeposittxs`, `getwithdrawaltxs`, `txnbridge`
- Names and labels of addresses: `getaddresstag`, `getlabelmasterlist`, `exportaddresstags`, `forwardresolve`
- Verification of zkSync and Stylus sources: `verifyzksyncsourcecode`, `verifystylus`
- Trades of prediction markets
- JSON-RPC methods that are not in the [proxy module](./reference/proxy.md); send them to the [RPC endpoint](../rpc/README.md)

The list of chains at `/v2/chainlist` is not served either.
