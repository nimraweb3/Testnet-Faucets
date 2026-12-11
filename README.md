# Testnet Faucets: Free Blockchain Testnet Tokens for Developers

A curated, community-maintained list of working free testnet faucets across EVM chains, Solana, Sui, Aptos, Starknet, Cosmos, and other networks. Every entry lists the actual requirements upfront, so you stop wasting time on faucets that reject you halfway through the claim.

Most faucet lists are just a wall of links. Half of them point to dead testnets (Goerli, Kovan, Rinkeby, Mumbai, all shut down), and none tell you what a faucet actually demands before it pays out. This list fixes both problems:

- Every entry lists what it demands: mainnet balance, account login, social post, captcha, or nothing at all
- Dead or deprecated testnets are marked clearly instead of silently included
- Networks with a known shutdown date, or that recently rebranded, are flagged so you don't build against something that's disappearing


## What is a Testnet Faucet?

A testnet faucet is a service that gives away free test tokens for a blockchain's test network. Test tokens have no real monetary value. They exist only to pay gas fees and simulate activity during development.

Developers use faucets because deploying and testing smart contracts costs gas. On mainnet, that gas costs real money. On a testnet, it costs nothing, thanks to faucets. If you're building a dApp, writing a contract, testing a wallet integration, or learning Web3, you will need test tokens, and a faucet is the standard way to get them.

## Quick Start: I Need Testnet Tokens, Where Do I Click?

If you just landed here and need tokens right now, start with the table below. It points you to the most reliable no-fuss option for the most common chains.

| You need | Go here | Why |
|---|---|---|
| Ethereum Sepolia ETH | [PoW Faucet (pk910.de)](https://sepolia-faucet.pk910.de/) | No account, no mainnet balance. Pay with a short CPU proof-of-work challenge. |
| Base Sepolia ETH | [thirdweb Base Sepolia Faucet](https://thirdweb.com/base-sepolia) | No login, no balance check. Up to 0.01 ETH per day. |
| Polygon Amoy POL | [Official Polygon Faucet](https://faucet.polygon.technology/) | No login. From Polygon Labs directly. |
| Arbitrum Sepolia ETH | [L2Faucet](https://l2faucet.com/) | Device attestation instead of mainnet balance or socials. |
| Optimism Sepolia ETH | [L2Faucet](https://l2faucet.com/) | Device attestation instead of mainnet balance or socials. No mainnet ETH needed. |
| BNB Testnet tBNB | [Official BNB Chain Faucet](https://www.bnbchain.org/en/testnet-faucet) | Captcha only. Also drips test BEP-20 tokens. |
| Solana Devnet SOL | [Official Solana Faucet](https://faucet.solana.com/) | Optional GitHub login for a higher limit. |
| Starknet Sepolia STRK | [Starknet Foundation Faucet](https://faucet.starknet.io/) | 100 STRK every 24h, no login. 1000 STRK with GitHub auth. |
| Sui Testnet SUI | [Official Sui Faucet](https://faucet.sui.io/) | Pick Testnet from the dropdown, paste address. Also works via Discord bot and CLI. |
| Aptos Devnet APT | [Aptos CLI or Petra Wallet](https://aptos.guide/build/apis/faucet-api) | Devnet has programmatic minting. Testnet requires the mint page with Google login. |
| Any of the above, in one tab | [Chainlink Faucets](https://faucets.chain.link/) (wallet connect) or [thirdweb Faucets](https://thirdweb.com/faucets) (no login on most EVM) | Single dashboard for many chains. Alchemy Faucets also available but needs 0.001 mainnet ETH on EVM chains. See [Multi-chain Faucets](#multi-chain-faucets-one-stop-shops). |

## Legend

Use the icons below to quickly tell what a faucet asks for before you click.

| Icon | Meaning |
|---|---|
| 🟢 | No requirements at all. Paste your address, done. |
| 🔑 | Free account signup (Alchemy, Infura, GetBlock, Google, GitHub, etc.) |
| 💰 | Requires a minimum mainnet balance or mainnet transaction history |
| 🐦 | Requires a social post (usually X/Twitter) |
| 🤖 | Captcha, proof-of-work, proof-of-humanity, or device-attestation challenge |
| 🐙 | GitHub account required or linked (sometimes optional for higher drip) |
| ⏳ | Rate limit applies (per address, per day, or custom cooldown) |
| ⚠️ | Network is deprecated, being retired, rebranded, or unstable. Read the note. |

## How to Pick the Right Faucet

Not all faucets are the same. Here is how to choose, in order of preference:

1. **🟢 No-requirement faucets** first. If one works for your chain, use it.
2. **🤖 Captcha or PoW** next. Better than handing over a login.
3. **🔑 Free infra account** if you already use Alchemy, Infura, QuickNode, etc. One login, many chains.
4. **💰 Mainnet-balance faucets** as a last resort. If you're new and have zero mainnet ETH, skip these and use one of the options above instead of buying real ETH just to claim test ETH.

## Table of Contents

### Ethereum and EVM L1 / L2

- [Ethereum](#ethereum) (Sepolia, Hoodi)
- [Base](#base)
- [Arbitrum](#arbitrum)
- [Optimism](#optimism)
- [Polygon](#polygon) (Amoy)
- [zkSync, Linea, Scroll](#zksync-linea-scroll)
- [BNB Smart Chain](#bnb-smart-chain)
- [Avalanche](#avalanche) (Fuji)
- [Fantom / Sonic](#fantom--sonic)
- [TRON](#tron)

### Non-EVM Ecosystems

- [Solana](#solana)
- [Starknet](#starknet)
- [Sui](#sui)
- [Aptos](#aptos)
- [Cosmos Ecosystem](#cosmos-ecosystem)

### Other EVM / Long-Tail Chains

- [NEAR](#near)
- [Tezos](#tezos)
- [Algorand](#algorand)
- [Cardano](#cardano)
- [XRP Ledger](#xrp-ledger)
- [Aurora](#aurora)
- [Cronos](#cronos)
- [Harmony](#harmony)
- [Fuse](#fuse)
- [Moonbeam](#moonbeam)
- [Energy Web](#energy-web)
- [Neon EVM](#neon-evm)

### References

- [Multi-chain Faucets (one-stop shops)](#multi-chain-faucets-one-stop-shops)
- [Deprecation Watch: Dead and Retiring Testnets](#deprecation-watch-dead-and-retiring-testnets)
- [Contributing](#contributing)
- [License](#license)

## Ethereum

### Sepolia (chain ID `11155111`) - the default EVM testnet

> ⚠️ **Sepolia is scheduled for retirement around September 30, 2026.** The Ethereum Foundation has confirmed this date. No single named successor had shipped as of this writing. If you're starting a project meant to outlive that date, check [blog.ethereum.org](https://blog.ethereum.org) before building deep tooling around it.

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Alchemy Sepolia Faucet](https://www.alchemy.com/faucets/ethereum-sepolia) | ETH | 0.1 ETH / 72h | � 0.001 minimum mainnet ETH balance + mainnet transaction activity | No Alchemy account required, but the same 0.001 ETH + mainnet-activity gate applies to all Alchemy EVM faucets. Also checks existing testnet balance is not too high. |
| [Google Cloud Web3 Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia) | ETH | 0.05 ETH / 24h | 🔑 Google account | No mainnet balance required for standard claims. Automated abuse checks occasionally trigger a balance gate. |
| [QuickNode Sepolia Faucet](https://faucet.quicknode.com/ethereum/sepolia) | ETH | 0.05 ETH / 12h | 💰 0.001 mainnet ETH | Connected address must hold 0.001 ETH on Ethereum mainnet. Optional tweet doubles the drip. |
| [Chainlink Faucet](https://faucets.chain.link/sepolia) | ETH + LINK | 0.5 ETH (+ 25 LINK) | 🔑 wallet connect (MetaMask/WalletConnect/Coinbase) | Also drips testnet LINK. Some regions/periods may require a small mainnet LINK balance as a sybil check. |
| [Infura Faucet / MetaMask Developer Faucet](https://www.infura.io/faucet) | ETH | 0.05 ETH / 24h | 🔑 Infura/ConsenSys/MetaMask Dev account + 💰 mainnet transaction history | Wallet must be linked to a MetaMask Developer Dashboard account. Also checks the address has actually transacted on mainnet before, not just holds a balance. |
| [PoW Faucet (pk910.de)](https://sepolia-faucet.pk910.de/) | ETH | variable | 🤖 browser proof-of-work challenge | No account, no mainnet balance. You pay with CPU time instead. Fully open source, self-hostable. |
| [GetBlock Faucet](https://getblock.io/faucet/eth-sepolia/) | ETH | 0.1 ETH / 24h | 🔑 free GetBlock account + 💰 0.005 minimum mainnet ETH balance | Stricter minimum balance gate than Alchemy or QuickNode. |
| [Chainstack Faucet](https://faucet.chainstack.com/sepolia-testnet-faucet) | ETH | up to 0.5 ETH / 24h | 🔑 Chainstack API key + 💰 0.002 mainnet ETH + mainnet transaction history | Tops your balance up to 0.5 ETH rather than a flat drip. Verifies the address is not freshly created. |

### Hoodi (chain ID `560048`) - validator/staking testnet, not for dApp testing

Hoodi replaced Holesky in 2025 for staking and protocol-level testing. Use Sepolia for dApps. Use Hoodi only for validator or deposit-contract work.

| Faucet | Token | Requirements | Notes |
|---|---|---|---|
| [Chainlink Hoodi Faucet](https://faucets.chain.link/hoodi) | ETH | 🔑 wallet connect |  |
| [Google Cloud Web3 Hoodi Faucet](https://cloud.google.com/application/web3/faucet/ethereum/hoodi) | ETH | 🔑 Google account |  |
| [Stakely Hoodi Faucet](https://stakely.io/faucet/ethereum-hoodi-testnet-eth) | ETH | 🤖 captcha + 🐦 tweet |  |
| [PoW Faucet Hoodi](https://hoodi-faucet.pk910.de/) | ETH | 🤖 proof-of-work | No account needed. |

## Base

L2 testnets run on their own balance. Sepolia ETH does **not** carry over to Base Sepolia, Arbitrum Sepolia, or OP Sepolia. Either claim from that chain's faucet directly, or bridge existing Sepolia ETH with the network's official testnet bridge.

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Alchemy Base Sepolia Faucet](https://www.alchemy.com/faucets/base-sepolia) | ETH | 0.1 ETH / 24h | 💰 0.001 minimum Ethereum mainnet ETH balance + mainnet activity | Same EVM-wide 0.001 ETH gate as all Alchemy faucets. No separate Alchemy account sign-in required. |
| [Coinbase Developer Platform Faucet](https://portal.cdp.coinbase.com/products/faucet) | ETH (+ USDC, EURC, cbBTC) | up to 0.1 ETH / 24h | 🔑 CDP (Coinbase) account | Official Base team faucet. No mainnet balance check. Also drips test USDC, EURC, and cbBTC. |
| [thirdweb Base Sepolia Faucet](https://thirdweb.com/base-sepolia) | ETH | up to 0.01 ETH / day | � wallet connect (EOA or social login via thirdweb) | Connect a wallet to claim. No mainnet balance check. |
| [L2Faucet](https://l2faucet.com/) | ETH | varies | 🤖 WebAuthn device attestation | Proves you're on a real device instead of checking wallet balance or socials. No mainnet ETH needed. |
| [Bware Labs Base Faucet](https://bwarelabs.com/faucets) | ETH | small drip / 24h | 🟢 no registration | No mainnet balance required. One claim per 24 hours. |
| [Ethereum Ecosystem Base Sepolia Faucet](https://www.ethereum-ecosystem.com/faucets/base-sepolia) | ETH | up to 0.5 ETH / 24h | 🟢 none | No login required. Each wallet can claim once every 24 hours. |

## Arbitrum

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Alchemy Arbitrum Sepolia Faucet](https://www.alchemy.com/faucets/arbitrum-sepolia) | ETH | 0.1 ETH / 24h | � 0.001 minimum Ethereum mainnet ETH (or Arbitrum One ETH) + mainnet activity | No Alchemy account required. Same 0.001 ETH + activity sybil gate as all Alchemy EVM faucets. |
| [QuickNode Arbitrum Faucet](https://faucet.quicknode.com/arbitrum/sepolia) | ETH | 0.1 ETH / 12h | 💰 0.001 Arbitrum One mainnet ETH (or 0.001 Ethereum mainnet ETH) | Connected address must hold 0.001 ETH on a related mainnet. |
| [Chainlink Faucet](https://faucets.chain.link/arbitrum-sepolia) | ETH + LINK | 0.5 ETH (+ 25 LINK) | 🔑 wallet connect | Also drips testnet LINK. |
| [L2Faucet](https://l2faucet.com/) | ETH | varies | 🤖 WebAuthn device attestation | Device attestation only. No mainnet balance, no socials, no login. |
| [GetBlock Arbitrum Sepolia Faucet](https://getblock.io/faucet/arb-sepolia/) | ETH | 0.1 ETH / 24h | 🔑 free GetBlock account + 💰 0.005 Arbitrum One ETH balance | Stricter minimum balance than other providers. |

## Optimism

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Alchemy Optimism Sepolia Faucet](https://www.alchemy.com/faucets/optimism-sepolia) | ETH | 0.1 ETH / 24h | 💰 0.001 minimum Ethereum mainnet ETH + mainnet transaction activity | Same 0.001 ETH gate as all Alchemy EVM faucets. No separate Alchemy sign-in. |
| [Superchain Faucet](https://console.optimism.io/faucet) | ETH | varies | 🔑 account + 💰 mainnet balance check | Official OP Foundation faucet. Also covers other OP Stack chains (Unichain, Mode, etc). |
| [Chainlink Faucet](https://faucets.chain.link/optimism-sepolia) | ETH + LINK | 0.5 ETH (+ 25 LINK) | 🔑 wallet connect | Also drips testnet LINK. |
| [L2Faucet](https://l2faucet.com/) | ETH | varies | 🤖 WebAuthn device attestation | No mainnet balance, no socials, no login. Device attestation replaces sybil checks. |

## Polygon

Polygon retired Mumbai in 2024. **Amoy is the only supported PoS testnet now.** If a tutorial mentions "Mumbai", it's outdated.

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Alchemy Polygon Amoy Faucet](https://www.alchemy.com/faucets/polygon-amoy) | POL | 0.5 POL/day (0.2 POL without login) | � 0.001 minimum Ethereum mainnet ETH balance + mainnet activity | Alchemy's EVM-wide 0.001 ETH gate still applies. Optional Alchemy account login unlocks the higher 0.5 POL/day tier. |
| [Chainlink Amoy Faucet](https://faucets.chain.link/polygon-amoy) | POL + LINK | varies | 🔑 wallet connect | Also drips testnet LINK. |
| [QuickNode Polygon Faucet](https://faucet.quicknode.com/polygon/amoy) | POL | 0.05 POL / 12h | 💰 0.001 mainnet ETH (or equivalent mainnet POL) | Same 0.001 mainnet balance gate as QuickNode's other EVM faucets. |
| [Official Polygon Faucet](https://faucet.polygon.technology/) | POL | varies | 🟢 none | Polygon Labs' own faucet. Paste address, no login or mainnet balance required. |

## zkSync, Linea, Scroll

| Faucet | Chain | Token | Drip | Requirements | Notes |
|---|---|---|---|---|---|
| [Chainstack zkSync Faucet](https://chainstack.com/faucets/) | zkSync Sepolia | ETH | varies | 🔑 Chainstack API key + 💰 mainnet balance check |  |
| [Linea Sepolia via Chainlink](https://faucets.chain.link/linea-sepolia) | Linea Sepolia | ETH + LINK | 0.5 ETH (+ 25 LINK) | 🔑 wallet connect | Also drips testnet LINK. |
| [GetBlock Scroll Faucet](https://getblock.io/faucet/) | Scroll Sepolia | ETH | 0.1 ETH / 24h | 🔑 free GetBlock account + 💰 0.005 mainnet ETH | Same stricter 0.005 ETH gate as GetBlock's other faucets. |
| [Alchemy Faucets](https://www.alchemy.com/faucets) | Scroll, zkSync | ETH | 0.1 ETH / 24h | � 0.001 minimum Ethereum mainnet ETH + mainnet activity | Listed under the Alchemy multi-chain hub. Same EVM-wide sybil gate. |
| [MetaMask Developer Faucet](https://docs.metamask.io/developer-tools/faucet/linea) | Linea Sepolia | ETH | varies | 🔑 MetaMask Developer account | Infura/ConsenSys backed. Requires MetaMask Dev Dashboard login. |
| [thirdweb Faucets](https://thirdweb.com/faucets) | Scroll, zkSync, Linea | ETH | ~0.01 ETH / day | � wallet connect | Small daily drips. No mainnet balance check. See multi-chain section. |

## BNB Smart Chain

Chain ID `97` (BSC Testnet). tBNB has no monetary value.

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Official BNB Chain Faucet](https://www.bnbchain.org/en/testnet-faucet) | tBNB + BEP-20 test tokens | up to 0.1 tBNB / 24h | 🤖 captcha | One request per 24h covers all supported tokens. Also drips BEP-20 test BTC, ETH, USDC, USDT. No mainnet balance required by the official faucet itself. |
| [QuickNode BNB Faucet](https://faucet.quicknode.com/binance-smart-chain/bnb-testnet) | tBNB | 0.01 tBNB / 12h | 💰 0.001 mainnet ETH | Multi-chain dashboard, same login as their other faucets. |
| [Chainlink BNB Faucet](https://faucets.chain.link/bnb-chain-testnet) | tBNB | varies | 🔑 wallet connect |  |
| [Chainstack BNB Faucet](https://faucet.chainstack.com/bnb-testnet-faucet) | tBNB | tops up to 0.5 BNB | 💰 0.08 mainnet ETH + mainnet transaction history | Stricter anti-bot check than most. Checks the address isn't freshly created. |
| [BNB Chain Discord/Telegram bot](https://docs.bnbchain.org/bnb-smart-chain/developers/faucet/) | tBNB | up to 0.3 tBNB / day | 🟢 none, just message the bot | Manual fallback when the web faucet is dry. |

> ⚠️ Be skeptical of random "BNB faucet 2026" blog posts pushing unfamiliar third-party sites. Several low-quality SEO pages surfaced during research for this list with padded, AI-generated filler content. Stick to the official faucet or the well-known infra providers above.

## Avalanche

### Fuji (C-Chain, chain ID `43113`)

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Official Avalanche Faucet (Core)](https://core.app/tools/testnet-faucet/) | AVAX | up to 2 AVAX | 💰 any mainnet AVAX balance, **or** 🔑 a Guild.xyz-issued coupon if you have none | Largest single drip, but the "Request" button is reported to sit disabled for wallets that fail the mainnet-balance check. |
| [Chainlink Fuji Faucet](https://faucets.chain.link/fuji) | AVAX + LINK | varies | 🔑 wallet connect | Also drips testnet LINK. |
| [QuickNode Avalanche Faucet](https://faucet.quicknode.com/avalanche/fuji) | AVAX | varies / 12h | 💰 0.001 mainnet ETH (or any AVAX on Avalanche C-Chain mainnet) + 🐦 optional tweet doubles the drip | Same 0.001 balance gate as other QuickNode EVM faucets. Tweet optional for bonus. |
| [thirdweb Fuji Faucet](https://thirdweb.com/avalanche-fuji) | AVAX | 0.01 AVAX/day | � wallet connect | Smaller drip, connect wallet to claim. No mainnet balance required. |

## Fantom / Sonic

> ⚠️ **Fantom rebranded to Sonic in 2024-2025.** The mainnet token is now `S`, not `FTM` (1:1 migration), and the current testnet is called **Sonic Blaze Testnet**, not "FantomTestnet" as in older lists. Sonic Labs has said the legacy Fantom Opera network will keep running at least through the end of 2026, but new projects should target Sonic.

| Faucet | Network | Token | Requirements | Notes |
|---|---|---|---|---|
| [Sonic Blaze Testnet Dashboard Faucet](https://docs.fantom.foundation/fantom-sonic/tutorials/claim-builders-testnet-ftm) | Sonic Blaze | S (test) | 🔑 connected wallet | 10 tokens per request, up to 5 claims/day per token. |
| [Chainlink Fantom Testnet Faucet](https://faucets.chain.link/fantom-testnet) | Fantom Opera Testnet (legacy) | FTM | 🔑 wallet connect | Legacy chain. Confirm you actually need Opera and not Sonic before using. |
| [thirdweb Sonic Faucet](https://thirdweb.com/fantom-sonic-builders-testnet) | Sonic Blaze | S (test) | 🟢 none | 0.01 FTM/day, no login. |

## TRON

| Faucet | Network | Token | Requirements | Notes |
|---|---|---|---|---|
| [TRON Shasta Faucet](https://shasta.tronex.io/) | Shasta testnet | TRX | 🟢 none | Older, primary TRON testnet. |
| [TRON Nile Faucet](https://nileex.io/join/getJoinPage) | Nile testnet | TRX | 🟢 none | Community-run, closer to current mainnet parameters than Shasta. |
| [Triangle Faucet](https://faucet.triangleplatform.com/) | Nile, Shasta | TRX | 🟢 none | See multi-chain section. |

## Solana

Solana has no mainnet faucet. Real SOL must be bought. **Devnet** is what application developers use. **Testnet** is for validator operators stress-testing protocol releases and resets more often.

| Faucet | Network | Token | Drip | Requirements | Notes |
|---|---|---|---|---|---|
| [Official Solana Faucet](https://faucet.solana.com/) | Devnet | SOL | ~2 SOL per request | 🐙 optional GitHub sign-in for a higher limit | Base limit is roughly 2 requests / 8h. Without GitHub you'll hit it fast. |
| [`solana airdrop` CLI](https://solana.com/developers/cookbook/development/airdrops-and-faucets) | Devnet | SOL | none on the public RPC | ⚠️ closed on api.devnet.solana.com and api.testnet.solana.com | The public RPC answers every airdrop with error 410 "The RPC faucet is closed on this cluster". Still works on `solana-test-validator`. For CI, fund one keypair from a web faucet and reuse it. |
| [QuickNode Solana Faucet](https://faucet.quicknode.com/solana/devnet) | Devnet | SOL | 1 SOL / 12h | 💰 0.05 SOL on Solana mainnet + 🔑 wallet connect | Connected wallet must hold at least 0.05 SOL on Solana mainnet. |
| [Chainstack Solana Faucet](https://chainstack.com/solana-faucet/) | Devnet | SOL | top-up model | 🔑 Chainstack API key | Won't over-fill a wallet near the cap. |
| [Solstack Devnet Faucet](https://solstack.xyz/tools/solana-devnet-faucet) | Devnet | SOL | 0.25 SOL per task, up to 2.5 SOL / 12h | 🐦 social tasks (follow, like, repost on X and others) + 🔑 wallet connect + ⏳ | No signup. Each task you open adds 0.25 SOL. Pays from its own wallet, so it works while the RPC faucet is closed. |

## Starknet

Starknet Sepolia uses STRK as the native gas token. ETH also exists on Starknet Sepolia for wrapped/bridged use cases. Alchemy previously had a Starknet faucet but it was deprecated.

| Faucet | Network | Token | Drip | Requirements | Notes |
|---|---|---|---|---|---|
| [Starknet Foundation Faucet](https://faucet.starknet.io/) | Sepolia | STRK | 100 STRK / 24h (1000 STRK with GitHub) | 🐙 optional GitHub sign-in for 10x drip | Official faucet. Paste a Starknet address. No login required for the base 100 STRK tier. |
| [Starknet-Faucet.vercel.app](https://starknet-faucet.vercel.app/) | Sepolia | STRK | ~100 STRK | 🔑 wallet connect or paste address | Community fallback listed in Starknet docs. |
| [Alchemy Faucets](https://www.alchemy.com/faucets) | Sepolia | STRK | varies | 🔑 free Alchemy account | Listed under the Alchemy multi-chain hub. |
| [Chainstack Faucets](https://chainstack.com/faucets/) | Sepolia | STRK | varies | 🔑 Chainstack API key |  |

## Sui

Sui has **Devnet** (bleeding edge, resets often) and **Testnet** (production-like, recommended for most devs). Both use the same faucet interface with a network dropdown.

| Faucet | Network | Token | Drip | Requirements | Notes |
|---|---|---|---|---|---|
| [Official Sui Faucet](https://faucet.sui.io/) | Testnet, Devnet | SUI | 0.5 SUI per request, rate-limited | 🟢 none | Select Testnet or Devnet from the network dropdown, paste address, request. |
| [Sui CLI `sui client faucet`](https://docs.sui.io/getting-started/onboarding/get-coins) | Testnet, Devnet, Localnet | SUI | varies | 🟢 none, just the CLI | Programmatic option for CI and scripts. |
| [Sui Discord Bot](https://discord.com/invite/sui) | Testnet, Devnet | SUI | varies | 🟢 none, join Discord and use `#testnet-faucet` / `#devnet-faucet` | Command: `!faucet <your-address>`. |
| [SUI Testnet Faucet (Zalalena)](https://sui-faucet.zalalena.com/) | Testnet | SUI | varies | 🤖 captcha | Up to 10 claims/day, 60-minute cooldown between claims. No login, no balance check. |
| [N1Stake Faucet](http://faucet.n1stake.com/) | Testnet, Devnet | SUI | varies | 🤖 captcha | Community faucet. Own limits separate from the official one. |
| [Triangle Faucet](https://faucet.triangleplatform.com/) | Testnet | SUI | varies | 🟢 none | See multi-chain section. |

## Aptos

Aptos has **Devnet** (faucet works programmatically via CLI/SDK/cURL) and **Testnet** (must use the web mint page with Google login). There is no faucet on Mainnet.

| Faucet | Network | Token | Drip | Requirements | Notes |
|---|---|---|---|---|---|
| [Aptos Devnet Faucet (CLI / SDK / cURL)](https://aptos.guide/build/apis/faucet-api) | Devnet | APT | up to 1 APT per call | 🟢 none, programmatic | Endpoint: `https://faucet.devnet.aptoslabs.com`. Most wallets (Petra, Pontem) have a built-in Devnet faucet button. |
| [Aptos Testnet Mint Page](https://aptos.dev/network/faucet) | Testnet | APT | varies | 🔑 Google sign-in + 🤖 captcha | Official. Sign in with Google, enter address, click Request APT. |
| [Petra Wallet built-in faucet](https://aptosnetwork.com/ecosystem/directory/category/wallets) | Devnet | APT | varies | 🟢 none, inside Petra wallet extension | Click the faucet button in Petra. Works for Devnet only. |
| [Triangle Faucet](https://faucet.triangleplatform.com/) | Testnet / Devnet | APT | varies | 🟢 none | See multi-chain section. |

## Cosmos Ecosystem

Cosmos chains each run their own testnets. Token distribution is usually handled either by a chain-specific Discord/Telegram bot, a validator-run web faucet, or (for staking tests) delegated directly from genesis. Below are the most widely used chains with publicly accessible faucets.

| Faucet | Chain | Testnet | Token | Requirements | Notes |
|---|---|---|---|---|---|
| [Osmosis Faucet](https://faucet.osmosis.zone/) | Osmosis | osmo-test-5 | OSMO | 🤖 captcha + Discord verification (in some cases) | Official Osmosis testnet faucet. Also used by many other Cosmos chains' test validators for interchain testing. |
| [Stakely Cosmos Hub Faucet](https://stakely.io/faucet/cosmos-atom/) | Cosmos Hub | Theta testnet | ATOM | 🤖 captcha | 0.0025 ATOM per claim. Validator-run by Stakely. |
| [Juno Discord Bot](https://junochain.com/docs-sub/validators/joining-the-testnets/) | Juno | uni | JUNO | 🟢 none, join Discord and post `$request <address>` | Juno's current CosmWasm testnet. |
| [Ping.pub Multi-Chain Faucet](https://ping.pub/) | 20+ Cosmos chains | various testnets | various | 🤖 captcha or 🔑 faucet pass | Covers many Cosmos SDK chains. Each chain has its own section. |
| [Triangle Faucet](https://faucet.triangleplatform.com/) | Various Cosmos chains | various testnets | various | 🟢 none | See multi-chain section. Good non-EVM coverage. |

## NEAR

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [NEAR Docs built-in faucet](https://docs.near.org/getting-started/faucet) | NEAR | small amount | 🟢 none | Official, native-NEAR only. |
| [near-faucet.io](https://near-faucet.io/) | NEAR + fungible test tokens | varies | 🤖 captcha | Also supports fungible testnet tokens (USDT-equivalent, etc), not just NEAR. |
| [Stakely NEAR Faucet](https://stakely.io/faucet/near-near) | NEAR | varies | 🤖 captcha + 🐦 tweet |  |

## Tezos

> ⚠️ Tezos test networks are **short-lived and rotate with protocol upgrades**. A network that's live today may be wound down within months. **Ghostnet** is the long-running, centrally-managed testnet meant to track Mainnet, but Tezos docs note active users are being migrated toward a successor called **Shadownet**. Always check [teztnets.com](https://teztnets.com/) for the current recommended network before relying on a faucet URL.

| Faucet | Requirements | Notes |
|---|---|---|
| [Official teztnets.com faucet](https://teztnets.com/) | 🟢 none | Central hub. Lists faucet links for every currently-active test network. |
| [Ghostnet Faucet](https://faucet.ghostnet.teztnets.com/) | 🟢 none | Paste a public key hash to receive tez. |

## Algorand

| Faucet | Requirements | Notes |
|---|---|---|
| [Algorand TestNet Dispenser](https://bank.testnet.algorand.network/) | 🔑 Google sign-in + 🤖 reCAPTCHA | Official dispenser. |
| [AlgoKit Dispenser API](https://dev.algorand.co/concepts/accounts/funding/) | 🔑 API access token | Programmatic option for CI. Auto-tops-up an account below a threshold rather than a manual claim. |

## Cardano

Cardano has two active public testnets: **Preview** and **Pre-Production (Pre-Prod)**. These are separate networks, not tiers of the same one. Pick the one your tooling targets.

| Faucet | Networks covered | Requirements | Notes |
|---|---|---|---|
| [Official Cardano Testnets Faucet](https://docs.cardano.org/cardano-testnets/tools/faucet) | Preview, Pre-Prod | 🟢 none for a standard claim. 🔑 optional API key for higher allocations | Also supports requesting a delegation to a stake pool for SPO testing, not just a plain balance top-up. |

## XRP Ledger

| Faucet | Requirements | Notes |
|---|---|---|
| [XRPL.org Testnet Faucet](https://xrpl.org/resources/dev-tools/xrp-faucets) | 🟢 none | Official. Also has a separate Devnet faucet for bleeding-edge amendments not yet on Testnet. |

## Aurora

Aurora is an EVM compatibility layer on top of NEAR.

| Faucet | Requirements | Notes |
|---|---|---|
| [Aurora Testnet Faucet](https://aurora.dev/faucet) | 🟢 none | Official. |
| [Triangle Aurora Faucet](https://faucet.triangleplatform.com/) | 🟢 none | Small drip, part of the Triangle multi-chain faucet. |

## Cronos

| Faucet | Requirements | Notes |
|---|---|---|
| [Cronos Testnet Faucet](https://cronos.org/faucet) | 🟢 none | Official, from the Cronos team. |

## Harmony

| Faucet | Requirements | Notes |
|---|---|---|
| [Harmony Testnet Faucet](https://faucet.pops.one/) | 🟢 none | Community-run. The old "Harmony DevNet" referenced in older lists is no longer a distinct target. Testnet is the active one. |

## Fuse

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [thirdweb Fuse Sparknet Faucet](https://thirdweb.com/fuse-sparknet/faucet) | FUSE | varies / 24h | 🟢 none |  |

## Moonbeam

| Faucet | Requirements | Notes |
|---|---|---|
| [Moonbase Alpha Faucet (via Element/Discord)](https://docs.moonbeam.network/builders/get-started/networks/moonbase/) | 🟢 none, request via Discord/Element chat | No standalone web form. Token requests go through the Moonbeam community chat. Check current docs for the exact channel, as this has moved before. |

## Energy Web

| Faucet | Token | Drip | Requirements | Notes |
|---|---|---|---|---|
| [Energy Web Volta Faucet](https://voltafaucet.energyweb.org/) | VT | varies | 🟢 none | Official. PoA testnet for energy-sector dApp/DID testing. |
| [thirdweb Volta Faucet](https://thirdweb.com/energy-web-volta-testnet) | VT | 0.01 VT/day | 🟢 none |  |

## Neon EVM

Neon is an EVM-compatibility layer running on Solana.

| Faucet | Requirements | Notes |
|---|---|---|
| [Neon EVM Devnet Faucet](https://neonfaucet.org/) | 🟢 none | Official. |

## Multi-chain Faucets (one-stop shops)

Useful if you're jumping between several testnets and don't want a dozen tabs open.

| Faucet | Chains covered | Requirements | Notes |
|---|---|---|---|
| [Alchemy Faucets](https://www.alchemy.com/faucets) | Sepolia, Hoodi, Base, Arbitrum, Optimism, Polygon Amoy, Starknet, Monad, Scroll, zkSync, and more | � 0.001 Ethereum mainnet ETH + mainnet activity gate on all EVM networks; Starknet has its own rules | No Alchemy sign-in required for most EVM networks, but the 0.001 ETH + activity sybil check is universal across Alchemy EVM faucets. |
| [QuickNode Multi-Chain Faucet](https://faucet.quicknode.com/) | 80+ networks incl. 15+ EVM chains, Solana, Base, BNB, Polygon, Ink, Berachain | 💰 0.001 mainnet ETH (EVM) or 0.05 SOL (Solana) on the corresponding mainnet | One drip per network every 12h. Optional promotional tweet doubles the drip on supported chains. |
| [Chainlink Faucets](https://faucets.chain.link/) | 30+ EVM testnets (Sepolia, Base, Arbitrum, OP, BNB, Fuji, Amoy, Linea, Fantom, Scroll, zkSync, and more) | 🔑 wallet connect (supported wallets only) | Drips 0.5 native ETH-equivalent + 25 testnet LINK on most supported EVM chains. Occasional mainnet LINK sybil check. |
| [Coinbase Developer Platform Faucet](https://portal.cdp.coinbase.com/products/faucet) | Base Sepolia, Ethereum Sepolia, Solana Devnet | 🔑 Coinbase/CDP account (no mainnet balance check) | Official faucets from Coinbase. Drips USDC, EURC, and cbBTC on Base Sepolia in addition to ETH. |
| [Chainstack Faucets](https://chainstack.com/faucets/) | Sepolia, Hoodi, Base, Solana, BNB, zkSync, Monad, Polygon Amoy, Starknet, and more | 🔑 Chainstack API key + 💰 mainnet balance + tx history checks on most chains | Supports an API for automated CI top-ups, and tops balances up to a cap rather than flat drips. |
| [thirdweb Faucets](https://thirdweb.com/faucets) | 500+ EVM chains including long-tail networks (Fuse, Aurora, Energy Web, Fantom/Sonic, Scroll, zkSync, Linea, Sonic Blaze, and many more) | � wallet connect or social login via thirdweb (no mainnet balance check on most chains) | Widest coverage of any EVM faucet hub. Drips are small (~0.01 native token/day per chain). No mainnet balance required. |
| [Triangle Faucet](https://faucet.triangleplatform.com/) | 40+ chains including Algorand, Cardano, Aptos, Sui, TRON, Stellar, Cosmos chains | 🟢 none | Good for non-EVM chains most multi-chain faucets skip. |
| [L2Faucet](https://l2faucet.com/) | Base, Arbitrum, Optimism (Sepolia variants) | 🤖 WebAuthn device attestation | No socials, no mainnet balance. Proves you're a real device instead. |
| [PoW Faucet (pk910.de)](https://sepolia-faucet.pk910.de/) | Sepolia, Hoodi, Ephemery | 🤖 proof-of-work | Fully open source, self-hostable ([repo](https://github.com/pk910/PoWFaucet)). |

## Deprecation Watch: Dead and Retiring Testnets

Testnets get shut down or rebranded constantly, and tutorials never get updated. If a guide points you to any of these, treat it as outdated.

| Network | Status |
|---|---|
| Goerli | Dead. Fully deprecated in 2024, replaced by Sepolia/Holesky. |
| Ropsten | Dead since 2022. |
| Rinkeby | Dead since 2024. |
| Kovan | Dead since 2022. |
| Ethereum Kiln (ETH2 beta testnet) | Dead. Was a pre-Merge staking testnet. Purpose obsolete since the Merge. |
| Polygon Mumbai | Dead since 2024. Use Polygon Amoy. |
| Holesky | Being phased out in favor of Hoodi for staking/validator testing. |
| Arbitrum Rinkeby / Arbitrum Goerli | Dead, tied to the Ethereum testnets they inherited from. Use Arbitrum Sepolia. |
| Fantom "FantomTestnet" (Opera legacy) | Being superseded by **Sonic Blaze Testnet** after the Fantom-to-Sonic rebrand. Opera legacy network is slated to keep running only through end of 2026. |
| Harmony DevNet | No longer listed as a distinct network in current Harmony docs. Testnet is the one that's actually maintained. |
| **Sepolia** | **Live, but scheduled for retirement around September 30, 2026.** Still the default for dApp testing today. |
| Tezos protocol test networks (Ithacanet, Jakartanet, Oxfordnet, etc.) | By design, short-lived. Each retires within months of the next protocol upgrade. Only Ghostnet (and its planned successor, Shadownet) are meant to be relied on long-term. |

## Contributing

Found a dead link, a wrong requirement, or a faucet that deserves a spot? PRs welcome. Please include:

1. The faucet URL
2. What network it's for
3. What it actually demands: mainnet balance amount, login type, social post, captcha, etc. Test it yourself before submitting.
4. Drip amount and rate limit, if known.

Keep entries factual. No referral links. No faucets that ask for a private key or seed phrase - that's not a faucet, that's a scam. No faucets that require KYC for testnet tokens.

## License

[MIT](LICENSE)
