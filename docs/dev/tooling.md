---
description: Developer tooling and infrastructure partners on MegaETH — RPC providers, block explorers, oracles, indexers, bridges, wallets, account abstraction, developer tooling, and more.
---

# Tooling and Infrastructure

## RPC Providers

| Provider       | Protocol           | Get Started                                                                    | Public Endpoint                                           | Mainnet   |
| -------------- | ------------------ | ------------------------------------------------------------------------------ | --------------------------------------------------------- | --------- |
| MegaETH        | HTTP               | [Docs](https://docs.megaeth.com/developer-docs/overview-2)                     | `https://mainnet.megaeth.com/rpc`                         | Supported |
| MegaETH        | WebSocket          | [Docs](https://docs.megaeth.com/developer-docs/overview-2)                     | `wss://mainnet.megaeth.com/ws`                            | Supported |
| Alchemy        | HTTP               | [Docs](https://www.alchemy.com/docs/megaeth/megaeth-api-overview)              | No public endpoint (API key required)                     | Supported |
| Alchemy        | WebSocket          | [Docs](https://www.alchemy.com/docs/megaeth/megaeth-api-overview)              | No public endpoint (API key required)                     | Supported |
| BoltRPC        | HTTP               | [Docs](https://boltrpc.io/networks/megaeth)                                    | No public endpoint (API key required)                     | Supported |
| BoltRPC        | WebSocket          | [Docs](https://boltrpc.io/networks/megaeth)                                    | No public endpoint (API key required)                     | Supported |
| QuickNode      | HTTP               | [Docs](https://www.quicknode.com/chains/megaeth)                               | No public endpoint (API key required)                     | Supported |
| QuickNode      | WebSocket          | [Docs](https://www.quicknode.com/chains/megaeth)                               | No public endpoint (API key required)                     | Supported |
| QuickNode      | Webhooks           | [Docs](https://www.quicknode.com/docs/megaeth/api-overview#supported-products) | No public endpoint (API key required)                     | Supported |
| Nirvana Labs   | HTTP               | [Docs](https://docs.nirvanalabs.io)                                            | No public endpoint (API key required)                     | Supported |
| Nirvana Labs   | WebSocket          | [Docs](https://docs.nirvanalabs.io)                                            | No public endpoint (API key required)                     | Supported |
| dRPC           | HTTP               | [Docs](https://drpc.org/chainlist/megaeth-mainnet-rpc)                         | `https://megaeth.drpc.org`                                | Supported |
| dRPC           | WebSocket          | [Docs](https://drpc.org/chainlist/megaeth-mainnet-rpc)                         | `wss://megaeth.drpc.org`                                  | Supported |
| GlobalStake    | HTTP               | [Docs](https://globalstake.io)                                                 | `https://rpc-megaeth-mainnet.globalstake.io`              | Supported |
| Liquify        | HTTP               | [Docs](https://portal.liquify.com/)                                            | `https://gateway.liquify.com/api=MEGAETHM2ONGJ26QTI0N1N6` | Supported |
| Dwellir        | HTTP               | [Docs](https://www.dwellir.com/networks/megaeth)                               | No public endpoint (API key required)                     | Supported |
| Dwellir        | WebSocket          | [Docs](https://www.dwellir.com/networks/megaeth)                               | No public endpoint (API key required)                     | Supported |
| Envio HyperRPC | HTTP _(read-only)_ | [Docs](https://docs.envio.dev/docs/HyperRPC/overview-hyperrpc)                 | `https://megaeth.rpc.hypersync.xyz`                       | Supported |
| Chainstack     | HTTP               | [Docs](https://chainstack.com/build-better-with-megaeth/)                      | No public endpoint (API key required)                     | Supported |
| node101        | HTTP               | [Docs](https://node101.io/en/rpc/megaeth)                                      | No public endpoint (paid plan required)                   | Supported |
| node101        | WebSocket          | [Docs](https://node101.io/en/rpc/megaeth)                                      | No public endpoint (paid plan required)                   | Supported |

---

## Explorers

| Explorer                                     | Mainnet   |
| -------------------------------------------- | --------- |
| [Etherscan](https://mega.etherscan.io)       | Supported |
| [Blockscout](https://megaeth.blockscout.com) | Supported |
| [Explore Mega](https://exploremega.xyz)      | Supported |

---

## Oracles

| Provider                                  | Get Started                                             | Mainnet Contract                                                                                                                                                                    | Feeds                                                                                                                                                                                            | Mainnet   |
| ----------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- |
| [Chainlink](https://chain.link)           | [Docs](https://docs.chain.link/)                        | [Data Streams](https://docs.chain.link/data-streams/supported-networks?streamsNetwork=mega), [Data Feeds](https://docs.chain.link/data-feeds/price-feeds/addresses?network=MegaETH) | [Data Streams](https://docs.chain.link/data-streams), [Data Feeds](https://docs.chain.link/data-feeds)                                                                                           | Supported |
| [Redstone](https://www.redstone.finance/) | [Docs](https://docs.redstone.finance/docs/introduction) | [Contract Addresses](https://app.redstone.finance/app/feeds/?networks=4326)                                                                                                         | [Push Model feeds](https://app.redstone.finance/app/feeds/?page=1&sortBy=popularity&sortDesc=false&perPage=32), [Pull Model](https://app.redstone.finance/app/pull-model/redstone-primary-prod/) | Supported |
| [Pyth](https://www.pyth.network/)         | [Docs](https://docs.pyth.network/price-feeds)           | `0x2880aB155794e7179c9eE2e38200202908C17B43`                                                                                                                                        | [Price Feeds](https://docs.pyth.network/price-feeds/contract-addresses/evm)                                                                                                                      | Supported |
| [Stork](https://www.stork.network/)       | [Docs](https://docs.stork.network)                      | `0xacC0a0cF13571d30B4b8637996F5D6D774d4fd62`                                                                                                                                        | Real-time price feeds                                                                                                                                                                            | Supported |

---

## Indexers

| Indexer                           | Get Started                                                                      | Supported Services                                                                                                                                                                                                           | Mainnet   |
| --------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| [Goldsky](https://goldsky.com)    | [Docs](https://docs.goldsky.com/chains/megaeth)                                  | [Subgraphs](https://docs.goldsky.com/chains/megaeth#subgraphs), [Mirror (Data Pipelines)](https://docs.goldsky.com/chains/megaeth#mirror)                                                                                    | Supported |
| [Envio](https://envio.dev/)       | [Docs](https://docs.envio.dev/docs/HyperIndex/contract-import)                   | [HyperIndex (Subgraphs)](https://docs.envio.dev/blog/how-to-index-megaeth-data-using-envio#hyperindex), [HyperSync (Data Access)](https://docs.envio.dev/blog/how-to-index-megaeth-data-using-envio#hypersync)               | Supported |
| [Mobula](https://mobula.io)       | [Docs](https://mobula.io/chain-mega)                                             | [Real-time Market & Wallet Data API](https://mobula.io/chain-mega), [Streams (WebSockets)](https://docs.mobula.io/indexing-stream/introduction)                                                                              | Supported |
| [The Graph](https://thegraph.com) | [Docs](https://thegraph.com/docs/en/supported-networks/megaeth/)                 | [Subgraphs](https://thegraph.com/docs/en/subgraphs/quick-start/)                                                                                                                                                             | Supported |
| [SQD](https://www.sqd.ai)         | [Docs](https://docs.sqd.dev/en/data/evm/megaeth-mainnet)                         | [Subsquid data lake / Portal API](https://docs.sqd.dev/en/data/evm/megaeth-mainnet), [Squid SDK](https://github.com/subsquid-labs/squid-megaeth-example)                                                                     | Supported |
| [GoldRush](https://goldrush.dev)  | [Docs](https://goldrush.dev/docs/chains/megaeth)                                 | [Foundational API](https://goldrush.dev/docs/goldrush-foundational-api), [Streaming API](https://goldrush.dev/docs/goldrush-streaming-api)                                                                                   | Supported |
| [Allium](https://allium.so)       | [Docs](https://docs.allium.so/historical-data/supported-blockchains/evm/megaeth) | [Historical Data](https://docs.allium.so/historical-data/supported-blockchains/evm/megaeth), [Realtime API](https://docs.allium.so/api/developer/overview), [Kafka Streams](https://docs.allium.so/api/datastreams/overview) | Supported |

---

## Data & Analytics

| Tool                                                                   | Mainnet   |
| ---------------------------------------------------------------------- | --------- |
| [Uptime Dashboard](https://uptime.megaeth.com)                         | Supported |
| [Dune Analytics](https://dune.com/blockchains/megaeth)                 | Supported |
| [Birdeye](https://birdeye.so/megaeth/find-gems)                        | Supported |
| [DexScreener](https://dexscreener.com/megaeth)                         | Supported |
| [Defined.fi](https://www.defined.fi/tokens/discover?network=mega)      | Supported |
| [Miniblocks](https://miniblocks.io)                                    | Supported |
| [DefiLlama](https://defillama.com/chain/megaeth)                       | Supported |
| [CoinGecko](https://www.coingecko.com/en/categories/megaeth-ecosystem) | Supported |
| [Grow The Pie](https://www.growthepie.com/chains/megaeth)              | Supported |

---

## Bridges & Interoperability

| Provider                                  | Get Started                                                                  | Mainnet   |
| ----------------------------------------- | ---------------------------------------------------------------------------- | --------- |
| [LayerZero](https://layerzero.network)    | [Docs](https://docs.layerzero.network)                                       | Supported |
| [Chainlink CCIP](https://chain.link/ccip) | [Docs](https://docs.chain.link/ccip/directory/mainnet/chain/megaeth-mainnet) | Supported |
| [Wormhole](https://wormhole.com)          | [Docs](https://docs.wormhole.com)                                            | Supported |
| [Hyperlane](https://hyperlane.xyz)        | [Docs](https://docs.hyperlane.xyz)                                           | Supported |
| [Across](https://across.to)               | [Docs](https://docs.across.to)                                               | Supported |
| [deBridge](https://debridge.finance)      | [Docs](https://docs.debridge.finance)                                        | Supported |
| [LiFi](https://li.fi)                     | [Docs](https://docs.li.fi)                                                   | Supported |
| [Socket](https://socket.tech)             | [Docs](https://docs.socket.tech)                                             | Supported |
| [Relay](https://relay.link)               | [Docs](https://docs.relay.link)                                              | Supported |
| [GasZip](https://www.gas.zip)             | [Docs](https://www.gas.zip)                                                  | Supported |

---

## Account Abstraction & Smart Accounts

| Provider                                       | Type                                                         | Get Started                                                       | Mainnet   |
| ---------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------- | --------- |
| [MOSS](https://joinmoss.megaeth.com)           | Passkey smart accounts, scoped session keys, gas sponsorship | [Docs](https://docs.megaeth.com/moss-docs/wallet/quickstart)      | Supported |
| [ZeroDev](https://zerodev.app)                 | Kernel smart accounts (ERC-4337)                             | [Docs](https://docs.zerodev.app)                                  | Supported |
| [Privy](https://privy.io)                      | Embedded wallets / headless signing                          | [Docs](https://docs.privy.io)                                     | Supported |
| [Safe](https://safe.global)                    | Multisig / smart account                                     | [Docs](https://docs.safe.global)                                  | Supported |
| [Protofire](https://protofire.io/)             | Safe multisig deployment and hosting                         | [Docs](https://protofire.io/blog/protofire-safe-beginners-guide/) | Supported |
| [MetaMask Smart Accounts](https://metamask.io) | Smart Accounts                                               | [Docs](https://docs.metamask.io/smart-accounts-kit)               | Supported |

---

## Wallets

| Wallet                                   | Type                                | Mainnet   |
| ---------------------------------------- | ----------------------------------- | --------- |
| [MOSS](https://account.megaeth.com)      | Embedded / web wallet with passkeys | Supported |
| [MetaMask](https://metamask.io)          | Browser / mobile                    | Supported |
| [Zerion](https://zerion.io)              | Mobile / web portfolio wallet       | Supported |
| [Rainbow](https://rainbow.me)            | Mobile wallet                       | Supported |
| [Bitget Wallet](https://web3.bitget.com) | Mobile / web wallet                 | Supported |
| [imToken](https://token.im)              | Mobile wallet                       | Supported |

---

## Developer Tooling

| Tool                                                   | Type                                                         | Get Started                                                                        | Mainnet   |
| ------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------------------------------- | --------- |
| [MOSS SDK](https://joinmoss.megaeth.com)               | TypeScript SDK, React hooks, wagmi connector                 | [Docs](https://docs.megaeth.com/moss-docs)                                         | Supported |
| [MOSS CLI](https://github.com/megaeth-labs/wallet-cli) | Scoped delegated keys, transfers, contract calls, automation | [Docs](https://docs.megaeth.com/moss-docs/wallet/cli)                              | Supported |
| [Tenderly](https://tenderly.co)                        | Debugging, simulation, alerts                                | [Docs](https://docs.tenderly.co)                                                   | Planned   |
| [mega-evm](https://github.com/megaeth-labs/mega-evm)   | EVM debugger / tx replay                                     | [Docs](https://github.com/megaeth-labs/mega-evm/blob/main/bin/mega-evme/README.md) | Supported |
| [Blocksec Phalcon](https://blocksec.com/phalcon)       | Transaction debugging & simulation                           | [App](https://blocksec.com/phalcon/explorer)                                       | Supported |

---

## Security & Compliance

| Provider                                              | Type                                   | Mainnet   |
| ----------------------------------------------------- | -------------------------------------- | --------- |
| [Chainalysis / Hexagate](https://www.chainalysis.com) | Blockchain analytics, threat detection | Supported |
| [TRM Labs](https://www.trmlabs.com)                   | Transaction risk & compliance          | Supported |
| [Cipherowl](https://cipherowl.ai)                     | On-chain security analytics            | Supported |

---

## On-Ramps & Payments

| Provider                             | Type                               | Get Started                                                      | Mainnet   |
| ------------------------------------ | ---------------------------------- | ---------------------------------------------------------------- | --------- |
| [Transak](https://transak.com)       | Fiat on-ramp                       | [Docs](https://docs.transak.com)                                 | Supported |
| [Ramp Network](https://ramp.network) | Fiat on-ramp                       | [Docs](https://docs.ramp.network)                                | Supported |
| [Meridian](https://mrdn.finance/)    | x402 micropayments (agent economy) | —                                                                | Supported |
| [Halliday](https://halliday.xyz)     | Crypto payments, onramps & swaps   | [Docs](https://docs.halliday.xyz)                                | Supported |
| [Swapper](https://swapper.finance)   | Deposit layer, onramp              | [Docs](https://docs.swapper.finance/getting-started/quick-start) | Supported |

---

## Custody

| Provider                                   | Mainnet   |
| ------------------------------------------ | --------- |
| [Fireblocks](https://www.fireblocks.com)   | Supported |
| [Anchorage Digital](https://anchorage.com) | Supported |
| [BitGo](https://bitgo.com)                 | Supported |

---
---
description: Developer tooling and infrastructure partners on MegaETH — RPC providers, block explorers, oracles, indexers, bridges, wallets, account abstraction, developer tooling, and more.
---

# Tooling and Infrastructure

## RPC Providers

| Provider       | Protocol           | Get Started                                                                    | Public Endpoint                                           | Mainnet   |
| -------------- | ------------------ | ------------------------------------------------------------------------------ | --------------------------------------------------------- | --------- |
| MegaETH        | HTTP               | [Docs](https://docs.megaeth.com/developer-docs/overview-2)                     | `https://mainnet.megaeth.com/rpc`                         | Supported |
| MegaETH        | WebSocket          | [Docs](https://docs.megaeth.com/developer-docs/overview-2)                     | `wss://mainnet.megaeth.com/ws`                            | Supported |
| Alchemy        | HTTP               | [Docs](https://www.alchemy.com/docs/megaeth/megaeth-api-overview)              | No public endpoint (API key required)                     | Supported |
| Alchemy        | WebSocket          | [Docs](https://www.alchemy.com/docs/megaeth/megaeth-api-overview)              | No public endpoint (API key required)                     | Supported |
| BoltRPC        | HTTP               | [Docs](https://boltrpc.io/networks/megaeth)                                    | No public endpoint (API key required)                     | Supported |
| BoltRPC        | WebSocket          | [Docs](https://boltrpc.io/networks/megaeth)                                    | No public endpoint (API key required)                     | Supported |
| QuickNode      | HTTP               | [Docs](https://www.quicknode.com/chains/megaeth)                               | No public endpoint (API key required)                     | Supported |
| QuickNode      | WebSocket          | [Docs](https://www.quicknode.com/chains/megaeth)                               | No public endpoint (API key required)                     | Supported |
| QuickNode      | Webhooks           | [Docs](https://www.quicknode.com/docs/megaeth/api-overview#supported-products) | No public endpoint (API key required)                     | Supported |
| Nirvana Labs   | HTTP               | [Docs](https://docs.nirvanalabs.io)                                            | No public endpoint (API key required)                     | Supported |
| Nirvana Labs   | WebSocket          | [Docs](https://docs.nirvanalabs.io)                                            | No public endpoint (API key required)                     | Supported |
| dRPC           | HTTP               | [Docs](https://drpc.org/chainlist/megaeth-mainnet-rpc)                         | `https://megaeth.drpc.org`                                | Supported |
| dRPC           | WebSocket          | [Docs](https://drpc.org/chainlist/megaeth-mainnet-rpc)                         | `wss://megaeth.drpc.org`                                  | Supported |
| GlobalStake    | HTTP               | [Docs](https://globalstake.io)                                                 | `https://rpc-megaeth-mainnet.globalstake.io`              | Supported |
| Liquify        | HTTP               | [Docs](https://portal.liquify.com/)                                            | `https://gateway.liquify.com/api=MEGAETHM2ONGJ26QTI0N1N6` | Supported |
| Dwellir        | HTTP               | [Docs](https://www.dwellir.com/networks/megaeth)                               | No public endpoint (API key required)                     | Supported |
| Dwellir        | WebSocket          | [Docs](https://www.dwellir.com/networks/megaeth)                               | No public endpoint (API key required)                     | Supported |
| Envio HyperRPC | HTTP _(read-only)_ | [Docs](https://docs.envio.dev/docs/HyperRPC/overview-hyperrpc)                 | `https://megaeth.rpc.hypersync.xyz`                       | Supported |
| Chainstack     | HTTP               | [Docs](https://chainstack.com/build-better-with-megaeth/)                      | No public endpoint (API key required)                     | Supported |
| node101        | HTTP               | [Docs](https://node101.io/en/rpc/megaeth)                                      | No public endpoint (paid plan required)                   | Supported |
| node101        | WebSocket          | [Docs](https://node101.io/en/rpc/megaeth)                                      | No public endpoint (paid plan required)                   | Supported |

---

## Explorers

| Explorer                                     | Mainnet   |
| -------------------------------------------- | --------- |
| [Etherscan](https://mega.etherscan.io)       | Supported |
| [Blockscout](https://megaeth.blockscout.com) | Supported |
| [Explore Mega](https://exploremega.xyz)      | Supported |

---

## Oracles

| Provider                                  | Get Started                                             | Mainnet Contract                                                                                                                                                                    | Feeds                                                                                                                                                                                            | Mainnet   |
| ----------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- |
| [Chainlink](https://chain.link)           | [Docs](https://docs.chain.link/)                        | [Data Streams](https://docs.chain.link/data-streams/supported-networks?streamsNetwork=mega), [Data Feeds](https://docs.chain.link/data-feeds/price-feeds/addresses?network=MegaETH) | [Data Streams](https://docs.chain.link/data-streams), [Data Feeds](https://docs.chain.link/data-feeds)                                                                                           | Supported |
| [Redstone](https://www.redstone.finance/) | [Docs](https://docs.redstone.finance/docs/introduction) | [Contract Addresses](https://app.redstone.finance/app/feeds/?networks=4326)                                                                                                         | [Push Model feeds](https://app.redstone.finance/app/feeds/?page=1&sortBy=popularity&sortDesc=false&perPage=32), [Pull Model](https://app.redstone.finance/app/pull-model/redstone-primary-prod/) | Supported |
| [Pyth](https://www.pyth.network/)         | [Docs](https://docs.pyth.network/price-feeds)           | `0x2880aB155794e7179c9eE2e38200202908C17B43`                                                                                                                                        | [Price Feeds](https://docs.pyth.network/price-feeds/contract-addresses/evm)                                                                                                                      | Supported |
| [Stork](https://www.stork.network/)       | [Docs](https://docs.stork.network)                      | `0xacC0a0cF13571d30B4b8637996F5D6D774d4fd62`                                                                                                                                        | Real-time price feeds                                                                                                                                                                            | Supported |

---

## Indexers

| Indexer                           | Get Started                                                                      | Supported Services                                                                                                                                                                                                           | Mainnet   |
| --------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| [Goldsky](https://goldsky.com)    | [Docs](https://docs.goldsky.com/chains/megaeth)                                  | [Subgraphs](https://docs.goldsky.com/chains/megaeth#subgraphs), [Mirror (Data Pipelines)](https://docs.goldsky.com/chains/megaeth#mirror)                                                                                    | Supported |
| [Envio](https://envio.dev/)       | [Docs](https://docs.envio.dev/docs/HyperIndex/contract-import)                   | [HyperIndex (Subgraphs)](https://docs.envio.dev/blog/how-to-index-megaeth-data-using-envio#hyperindex), [HyperSync (Data Access)](https://docs.envio.dev/blog/how-to-index-megaeth-data-using-envio#hypersync)               | Supported |
| [Mobula](https://mobula.io)       | [Docs](https://mobula.io/chain-mega)                                             | [Real-time Market & Wallet Data API](https://mobula.io/chain-mega), [Streams (WebSockets)](https://docs.mobula.io/indexing-stream/introduction)                                                                              | Supported |
| [The Graph](https://thegraph.com) | [Docs](https://thegraph.com/docs/en/supported-networks/megaeth/)                 | [Subgraphs](https://thegraph.com/docs/en/subgraphs/quick-start/)                                                                                                                                                             | Supported |
| [SQD](https://www.sqd.ai)         | [Docs](https://docs.sqd.dev/en/data/evm/megaeth-mainnet)                         | [Subsquid data lake / Portal API](https://docs.sqd.dev/en/data/evm/megaeth-mainnet), [Squid SDK](https://github.com/subsquid-labs/squid-megaeth-example)                                                                     | Supported |
| [GoldRush](https://goldrush.dev)  | [Docs](https://goldrush.dev/docs/chains/megaeth)                                 | [Foundational API](https://goldrush.dev/docs/goldrush-foundational-api), [Streaming API](https://goldrush.dev/docs/goldrush-streaming-api)                                                                                   | Supported |
| [Allium](https://allium.so)       | [Docs](https://docs.allium.so/historical-data/supported-blockchains/evm/megaeth) | [Historical Data](https://docs.allium.so/historical-data/supported-blockchains/evm/megaeth), [Realtime API](https://docs.allium.so/api/developer/overview), [Kafka Streams](https://docs.allium.so/api/datastreams/overview) | Supported |

---

## Data & Analytics

| Tool                                                                   | Mainnet   |
| ---------------------------------------------------------------------- | --------- |
| [Uptime Dashboard](https://uptime.megaeth.com)                         | Supported |
| [Dune Analytics](https://dune.com/blockchains/megaeth)                 | Supported |
| [Birdeye](https://birdeye.so/megaeth/find-gems)                        | Supported |
| [DexScreener](https://dexscreener.com/megaeth)                         | Supported |
| [Defined.fi](https://www.defined.fi/tokens/discover?network=mega)      | Supported |
| [Miniblocks](https://miniblocks.io)                                    | Supported |
| [DefiLlama](https://defillama.com/chain/megaeth)                       | Supported |
| [CoinGecko](https://www.coingecko.com/en/categories/megaeth-ecosystem) | Supported |
| [Grow The Pie](https://www.growthepie.com/chains/megaeth)              | Supported |

---

## Bridges & Interoperability

| Provider                                  | Get Started                                                                  | Mainnet   |
| ----------------------------------------- | ---------------------------------------------------------------------------- | --------- |
| [LayerZero](https://layerzero.network)    | [Docs](https://docs.layerzero.network)                                       | Supported |
| [Chainlink CCIP](https://chain.link/ccip) | [Docs](https://docs.chain.link/ccip/directory/mainnet/chain/megaeth-mainnet) | Supported |
| [Wormhole](https://wormhole.com)          | [Docs](https://docs.wormhole.com)                                            | Supported |
| [Hyperlane](https://hyperlane.xyz)        | [Docs](https://docs.hyperlane.xyz)                                           | Supported |
| [Across](https://across.to)               | [Docs](https://docs.across.to)                                               | Supported |
| [deBridge](https://debridge.finance)      | [Docs](https://docs.debridge.finance)                                        | Supported |
| [LiFi](https://li.fi)                     | [Docs](https://docs.li.fi)                                                   | Supported |
| [Socket](https://socket.tech)             | [Docs](https://docs.socket.tech)                                             | Supported |
| [Relay](https://relay.link)               | [Docs](https://docs.relay.link)                                              | Supported |
| [GasZip](https://www.gas.zip)             | [Docs](https://www.gas.zip)                                                  | Supported |

---

## Account Abstraction & Smart Accounts

| Provider                                       | Type                                                         | Get Started                                                       | Mainnet   |
| ---------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------- | --------- |
| [MOSS](https://joinmoss.megaeth.com)           | Passkey smart accounts, scoped session keys, gas sponsorship | [Docs](https://docs.megaeth.com/moss-docs/wallet/quickstart)      | Supported |
| [ZeroDev](https://zerodev.app)                 | Kernel smart accounts (ERC-4337)                             | [Docs](https://docs.zerodev.app)                                  | Supported |
| [Privy](https://privy.io)                      | Embedded wallets / headless signing                          | [Docs](https://docs.privy.io)                                     | Supported |
| [Safe](https://safe.global)                    | Multisig / smart account                                     | [Docs](https://docs.safe.global)                                  | Supported |
| [Protofire](https://protofire.io/)             | Safe multisig deployment and hosting                         | [Docs](https://protofire.io/blog/protofire-safe-beginners-guide/) | Supported |
| [MetaMask Smart Accounts](https://metamask.io) | Smart Accounts                                               | [Docs](https://docs.metamask.io/smart-accounts-kit)               | Supported |

---

## Wallets

| Wallet                                   | Type                                | Mainnet   |
| ---------------------------------------- | ----------------------------------- | --------- |
| [MOSS](https://account.megaeth.com)      | Embedded / web wallet with passkeys | Supported |
| [MetaMask](https://metamask.io)          | Browser / mobile                    | Supported |
| [Zerion](https://zerion.io)              | Mobile / web portfolio wallet       | Supported |
| [Rainbow](https://rainbow.me)            | Mobile wallet                       | Supported |
| [Bitget Wallet](https://web3.bitget.com) | Mobile / web wallet                 | Supported |
| [imToken](https://token.im)              | Mobile wallet                       | Supported |

---

## Developer Tooling

| Tool                                                   | Type                                                         | Get Started                                                                        | Mainnet   |
| ------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------------------------------- | --------- |
| [MOSS SDK](https://joinmoss.megaeth.com)               | TypeScript SDK, React hooks, wagmi connector                 | [Docs](https://docs.megaeth.com/moss-docs)                                         | Supported |
| [MOSS CLI](https://github.com/megaeth-labs/wallet-cli) | Scoped delegated keys, transfers, contract calls, automation | [Docs](https://docs.megaeth.com/moss-docs/wallet/cli)                              | Supported |
| [Tenderly](https://tenderly.co)                        | Debugging, simulation, alerts                                | [Docs](https://docs.tenderly.co)                                                   | Planned   |
| [mega-evm](https://github.com/megaeth-labs/mega-evm)   | EVM debugger / tx replay                                     | [Docs](https://github.com/megaeth-labs/mega-evm/blob/main/bin/mega-evme/README.md) | Supported |
| [Blocksec Phalcon](https://blocksec.com/phalcon)       | Transaction debugging & simulation                           | [App](https://blocksec.com/phalcon/explorer)                                       | Supported |

---

## Security & Compliance

| Provider                                              | Type                                   | Mainnet   |
| ----------------------------------------------------- | -------------------------------------- | --------- |
| [Chainalysis / Hexagate](https://www.chainalysis.com) | Blockchain analytics, threat detection | Supported |
| [TRM Labs](https://www.trmlabs.com)                   | Transaction risk & compliance          | Supported |
| [Cipherowl](https://cipherowl.ai)                     | On-chain security analytics            | Supported |

---

## On-Ramps & Payments

| Provider                             | Type                               | Get Started                       | Mainnet   |
| ------------------------------------ | ---------------------------------- | --------------------------------- | --------- |
| [Transak](https://transak.com)       | Fiat on-ramp                       | [Docs](https://docs.transak.com)  | Supported |
| [Ramp Network](https://ramp.network) | Fiat on-ramp                       | [Docs](https://docs.ramp.network) | Supported |
| [Meridian](https://mrdn.finance/)    | x402 micropayments (agent economy) | —                                 | Supported |
| [Halliday](https://halliday.xyz)     | Crypto payments, onramps & swaps   | [Docs](https://docs.halliday.xyz) | Supported |

---

## Custody

| Provider                                   | Mainnet   |
| ------------------------------------------ | --------- |
| [Fireblocks](https://www.fireblocks.com)   | Supported |
| [Anchorage Digital](https://anchorage.com) | Supported |
| [BitGo](https://bitgo.com)                 | Supported |

---
