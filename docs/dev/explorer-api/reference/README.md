---
description: List of all modules and actions of the MegaETH Testnet explorer API.
---

# Explorer API reference

These are all actions of the [explorer API](../README.md).
Any other action returns `Error! Missing Or invalid Action name`.

## Accounts

| `module`  | `action`                                                                          | Returns                                                                                                      |
| --------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `account` | [`balance`](./account-balance.md)                                                 | The ether balance of one account in wei                                                                      |
| `account` | [`balancemulti`](./account-balancemulti.md)                                       | The ether balances of up to 20 accounts in wei                                                               |
| `account` | [`balancehistory`](./account-balancehistory.md)                                   | The ether balance that an account had after a given block, in wei                                            |
| `account` | [`txlist`](./account-txlist.md)                                                   | The transactions that an account sent or received, and for a contract also the transaction that created it   |
| `account` | [`txlistinternal`](./account-txlistinternal.md)                                   | Transfers of ether that contracts made inside of transactions, by account, by transaction, or by block range |
| `account` | [`tokentx`](./account-tokentx.md)                                                 | ERC-20 transfers of an account, of a token, or of an account in one token                                    |
| `account` | [`tokennfttx`](./account-tokennfttx.md), [`token1155tx`](./account-tokennfttx.md) | NFT transfers of an account, of a collection, or of an account in one collection                             |
| `account` | [`tokenbalance`](./account-tokenbalance.md)                                       | The ERC-20 balance of one account in one token                                                               |
| `account` | [`tokenbalancehistory`](./account-tokenbalancehistory.md)                         | The ERC-20 balance that an account had after a given block                                                   |
| `account` | [`addresstokenbalance`](./account-addresstokenbalance.md)                         | All ERC-20 tokens that an account holds, with their balances                                                 |
| `account` | [`addresstokennftbalance`](./account-addresstokennftbalance.md)                   | The NFT collections of which an account holds items, ERC-721 and ERC-1155                                    |
| `account` | [`addresstokennftinventory`](./account-addresstokennftinventory.md)               | The token IDs that an account holds in one ERC-721 collection                                                |
| `account` | [`getminedblocks`](./account-getminedblocks.md)                                   | Blocks with the fees that their block producer received, newest first                                        |

## Blocks

| `module` | `action`                                            | Returns                                                                        |
| -------- | --------------------------------------------------- | ------------------------------------------------------------------------------ |
| `block`  | [`getblocknobytime`](./block-getblocknobytime.md)   | The number of the block that is closest to a given time                        |
| `block`  | [`getblockcountdown`](./block-getblockcountdown.md) | How many blocks remain until a future block, and the estimated time in seconds |
| `block`  | [`getblocktxnscount`](./block-getblocktxnscount.md) | The number of transactions and of ERC-20 transfers in one block                |

## Contracts

| `module`   | `action`                                                                                              | Returns                                                                                                     |
| ---------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `contract` | [`getabi`](./contract-getabi.md)                                                                      | The ABI of a verified contract as a JSON text                                                               |
| `contract` | [`getsourcecode`](./contract-getsourcecode.md)                                                        | The sources, the ABI, and the compiler settings of a verified contract, and whether the contract is a proxy |
| `contract` | [`getcontractcreation`](./contract-getcontractcreation.md)                                            | Who created up to five contracts, in which transaction, and with which bytecode                             |
| `contract` | [`verifysourcecode`](./contract-verifysourcecode.md), [`verifyvyper`](./contract-verifysourcecode.md) | Submits the sources of a contract for verification                                                          |
| `contract` | [`checkverifystatus`](./contract-checkverifystatus.md)                                                | The state of a verification that was submitted with [`verifysourcecode`](./contract-verifysourcecode.md)    |
| `contract` | [`verifyproxycontract`](./contract-verifyproxycontract.md)                                            | A GUID with which `checkproxyverification` answers whether a contract is a proxy                            |
| `contract` | [`checkproxyverification`](./contract-checkproxyverification.md)                                      | The current implementation of a proxy                                                                       |

## Gas

| `module`     | `action`                                 | Returns                       |
| ------------ | ---------------------------------------- | ----------------------------- |
| `gastracker` | [`gasoracle`](./gastracker-gasoracle.md) | The current gas price in gwei |

## Rate limit

| `module`      | `action`                                      | Returns                                               |
| ------------- | --------------------------------------------- | ----------------------------------------------------- |
| `getapilimit` | [`getapilimit`](./getapilimit-getapilimit.md) | How many requests you have left in the current minute |

## Logs

| `module` | `action`                       | Returns                                                       |
| -------- | ------------------------------ | ------------------------------------------------------------- |
| `logs`   | [`getLogs`](./logs-getLogs.md) | Event logs by contract, topics, and block range, oldest first |

## Statistics

| `module` | `action`                                                | Returns                                                       |
| -------- | ------------------------------------------------------- | ------------------------------------------------------------- |
| `stats`  | [`tokensupply`](./stats-tokensupply.md)                 | The total supply of an ERC-20 token                           |
| `stats`  | [`tokensupplyhistory`](./stats-tokensupplyhistory.md)   | The total supply that an ERC-20 token had after a given block |
| `stats`  | [`dailytx`](./stats-dailytx.md)                         | The number of transactions per day                            |
| `stats`  | [`dailygasused`](./stats-dailygasused.md)               | The gas used per day                                          |
| `stats`  | [`dailyavggaslimit`](./stats-dailyavggaslimit.md)       | The average block gas limit per day                           |
| `stats`  | [`dailynetutilization`](./stats-dailynetutilization.md) | The used share of the block gas limit per day                 |
| `stats`  | [`dailyblkcount`](./stats-dailyblkcount.md)             | The number of blocks per day                                  |
| `stats`  | [`dailyavgblocktime`](./stats-dailyavgblocktime.md)     | The average time between blocks per day                       |

## Tokens

| `module` | `action`                                          | Returns                                                                |
| -------- | ------------------------------------------------- | ---------------------------------------------------------------------- |
| `token`  | [`tokeninfo`](./token-tokeninfo.md)               | The name, symbol, decimals, type, and total supply of a token          |
| `token`  | [`tokenholderlist`](./token-tokenholderlist.md)   | The holders of an ERC-20 token, the largest first                      |
| `token`  | [`tokenholdercount`](./token-tokenholdercount.md) | The number of holders of an ERC-20 token                               |
| `token`  | [`topholders`](./token-topholders.md)             | The largest holders of an ERC-20 token, and whether each is a contract |
| `token`  | [`tokensupply`](./stats-tokensupply.md)           | The same as `tokensupply` in the module `stats`                        |

## Transactions

| `module`      | `action`                                                    | Returns                                    |
| ------------- | ----------------------------------------------------------- | ------------------------------------------ |
| `transaction` | [`getstatus`](./transaction-getstatus.md)                   | Whether a transaction failed               |
| `transaction` | [`gettxreceiptstatus`](./transaction-gettxreceiptstatus.md) | The status in the receipt of a transaction |

## JSON-RPC

The module [`proxy`](./proxy.md) passes 14 JSON-RPC methods to the node.
