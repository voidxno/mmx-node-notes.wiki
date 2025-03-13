_**[ DRAFT/REVIEW - 13mar2025 ]**_

What is the [MMX blockchain](https://mmx.network/) ?

## TLDR;

- A **native L1 blockchain**, truly independent and decentralized
  - Mainnet **launched** 17jan2025
  - Designed as a real stable currency, cryptos original goal
- **500 TPS**, 10 sec block time, consistent
  - **Written from scratch** in high performance C++ code
  - Easily handle 1000 TPS in future
  - Nodes on regular home hardware and internet connections
- Security by **Proof of Space and Time** (**PoST**)
  - **More energy efficient** than Proof of Work (PoW)
  - **More decentralized** than Proof of Stake (PoS)
- **Feature rich** compatible L1 on-chain logic
  - Enhancing proven logic, and creating new
  - High-level VM for Smart Contracts
  - Smart Contract offer trading, fixed price, OTC
  - Liquidity pool swap trading, AMM, multi-fee tiers
  - Native token support, MMX one of them
  - Account model ECDSA signatures, seamless integration
- **Feature rich** node:
  - Built-in Block Explorer, Wallet, Market, Swap, RPC, and more

## Compare

Native L1 blockchain logic, without any L2 scaling.


| | MMX | Bitcoin | Ethereum | Chia |
| :--- | :--- | :--- | :--- | :--- |
| Consensus | [PoST](## "Proof of Space and Time") | [PoW](## "Proof of Work") | [PoS](## "Proof of Stake") | [PoST](## "Proof of Space and Time") |
| [TPS](## "Transactions per Second, real simplest-TX capacity, ignoring TX-fees") (capacity) | 500 _<sup>[(i)](## "250M cost limit / 50K cost simplest-TX / blocktime = ~500")</sup>_ | 12 _<sup>[(i)](## "1 MB / 140 bytes SegWit-TX / blocktime = ~12")</sup>_ | 119 _<sup>[(i)](## "30M gas limit / 21K gas simplest-TX / blocktime = ~119")</sup>_ | 35 _<sup>[(i)](## "Documented as 20-40 TPS, real life stress test have shown 35")</sup>_ |
| [Blocktime/TX](## "Average time it takes to create a new block with TX-es") (average) | ~10 sec _<sup>[(i)](## "Blocktime 10 sec, ~1.5% non-TX blocks, average TX blocktime = ~10 sec")</sup>_ | ~600 sec _<sup>[(i)](## "Average blocktime statistics = ~10 min (~600 sec)")</sup>_ | ~12 sec _<sup>[(i)](## "Average blocktime statistics = ~12 sec")</sup>_ | ~56 sec _<sup>[(i)](## "Blocktime 18.75 sec, 2/3 non-TX blocks, average TX blocktime = ~56 sec")</sup>_ |
| Smart Contracts (VM) | Yes | No | Yes | Yes |
| Feature Rich (L1) | Yes | No | Basic | Yes |

Decentralized:
- **Ethereum**: Less decentralized. Staking concentrated at a few large pools, and staking requirement for running a validator.
- **XRP**: Not truly decentralized. Centralized list of approved validators, and concentrated token distribution to a few entities.
- **Solana**: Not truly decentralized. High hardware and internet requirements for validators, large staking pools, token distribution.

## History

- **Jan2025**: Mainnet live 17jan2025, **MMX**
- **Oct2022**: Testnets 8-12, first incentivized
- **Dec2021**: Testnets 1-7, development started, **by Max**

## Tokenomics

- Detailed info in [whitepaper](https://docs.mmx.network/MMX_Whitepaper_290125.pdf)
- No pre-mine, no pre-farm
- Incentivized testnets, open to everyone
- Transparently written on mainnet genesis, [records](https://github.com/madMAx43v3r/mmx-node/tree/master/data) on Github
- Majority to farmers, +99%, not developers, with &lt;1% of netspace

## Resources

- [Homepage](https://mmx.network/)
- [Documentation](https://docs.mmx.network/)
- [GitHub](https://github.com/madMAx43v3r/mmx-node)
- [Explorer](https://explore.mmx.network/)
- [X Feed](https://x.com/MMX_Network_)
- [Discord](https://discord.gg/BswFhNkMzY)
- [MMXplorer](https://mmxplorer.com/)