# Awesome Testnet Faucets

A curated, honest list of working testnet faucets across EVM chains, Solana, Cosmos-adjacent and non-EVM networks — with the actual requirements for each one, so you stop wasting time on faucets that reject you halfway through.

Most faucet lists are just a wall of links. Half of them point to dead testnets (Goerli, Kovan, Rinkeby, Mumbai — all shut down), and none tell you *what a faucet actually wants from you* before it pays out. This list fixes both problems:

- Every entry lists what it demands: mainnet balance, account login, social post, captcha, or nothing at all
- Dead or deprecated testnets are marked clearly instead of silently included
- Networks with a known shutdown date, or that recently rebranded, are flagged so you don't build against something that's disappearing

> Last verified: August 2026. Faucet drip amounts and requirements change often — if you find something outdated, open a PR (see [Contributing](#contributing)).

## Legend

| Icon | Meaning |
|---|---|
| 🟢 | No requirements — just paste your address |
| 🔑 | Free account signup (Alchemy, Infura, GetBlock, Google, etc.) |
| 💰 | Requires a minimum mainnet balance in your wallet |
| 🐦 | Requires a social post (usually X/Twitter) |
| 🤖 | Captcha or proof-of-work/proof-of-humanity challenge |
| 🐙 | GitHub account required/linked |
| ⏳ | Rate limit noted (per address or per day) |
| ⚠️ | Network is deprecated, being retired, rebranded, or unstable — read the note |

## Contents

- [Ethereum](#ethereum)
- [Layer 2s](#layer-2s) — Base, Arbitrum, Optimism, Polygon, zkSync/Linea/Scroll
- [Solana](#solana)
- [BNB Smart Chain](#bnb-smart-chain)
- [Avalanche](#avalanche)
- [Fantom / Sonic](#fantom--sonic)
- [TRON](#tron)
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
- [Multi-chain faucets](#multi-chain-faucets-one-stop-shops)
- [⚠️ Deprecation Watch](#️-deprecation-watch)
- [Contributing](#contributing)

---

## Ethereum

### Sepolia (chain ID `11155111`) — the default EVM testnet

> ⚠️ **Sepolia is scheduled for retirement around September 30, 2026.** The Ethereum Foundation has confirmed this date; no single named successor had shipped as of this writing. If you're starting a project meant to outlive that date, check [blog.ethereum.org](https://blog.ethereum.org) before building deep tooling around it.

| Faucet | Drip | Requirements | Notes |
|---|---|---|---|
| [Alchemy Sepolia Faucet](https://www.alchemy.com/faucets/ethereum-sepolia) | 0.1 ETH / 72h | 🔑 free Alchemy account | No mainnet balance needed. Most reliable of the big providers. |
| [Google Cloud Web3 Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia) | Varies | 🔑 Google account | No mainnet ETH required. |
| [QuickNode Sepolia Faucet](https://faucet.quicknode.com/ethereum/sepolia) | 0.05 ETH / 12h | 💰 0.001 mainnet ETH | Multi-chain — same login works for other testnets below. |
| [Chainlink Faucet](https://faucets.chain.link/sepolia) | 0.1 ETH | 🔑 wallet connect (MetaMask/WalletConnect/Coinbase) | Also drips testnet LINK. |
| [Infura Faucet](https://www.infura.io/faucet) | 0.05 ETH / 24h | 💰 mainnet transaction history | Checks that your address has actually transacted on mainnet before, not just holds a balance. |
| [PoW Faucet (pk910.de)](https://sepolia-faucet.pk910.de/) | Variable | 🤖 browser proof-of-work challenge | No account, no mainnet balance — you pay with CPU time instead. Open source, self-hostable. |
| [GetBlock Faucet](https://getblock.io/faucet/eth-sepolia/) | 0.1 ETH / 24h | 🔑 free GetBlock account | |
| [Chainstack Faucet](https://faucet.chainstack.com/sepolia-testnet-faucet) | up to 0.5 ETH / 24h | 🔑 Chainstack API key + 💰 0.002 mainnet ETH | Tops your balance up to 0.5 ETH rather than a flat drip. |

### Hoodi (chain ID `560048`) — validator/staking testnet, not for dApp testing

Hoodi replaced Holesky in 2025 for staking and protocol-level testing. Use Sepolia for dApps; use Hoodi only for validator or deposit-contract work.

| Faucet | Requirements | Notes |
|---|---|---|
| [Chainlink Hoodi Faucet](https://faucets.chain.link/hoodi) | 🔑 wallet connect | |
| [Google Cloud Web3 Hoodi Faucet](https://cloud.google.com/application/web3/faucet/ethereum/hoodi) | 🔑 Google account | |
| [Stakely Hoodi Faucet](https://stakely.io/faucet/ethereum-hoodi-testnet-eth) | 🤖 captcha + 🐦 tweet | |
| [PoW Faucet Hoodi](https://hoodi-faucet.pk910.de/) | 🤖 proof-of-work | No account needed. |

---

## Layer 2s

L2 testnets run on their own balance — Sepolia ETH does **not** carry over to Base Sepolia, Arbitrum Sepolia, or OP Sepolia. Either claim from that chain's faucet directly, or bridge existing Sepolia ETH with the network's official testnet bridge.

### Base

| Faucet | Drip | Requirements | Notes |
|---|---|---|---|
| [Alchemy Base Sepolia Faucet](https://www.alchemy.com/faucets/base-sepolia) | up to 0.5 ETH / day | 💰 0.001 mainnet ETH | |
| [Coinbase Developer Platform Faucet](https://portal.cdp.coinbase.com/products/faucet) | Varies | 🔑 CDP account | Official Base team faucet. |
| [thirdweb Base Sepolia Faucet](https://thirdweb.com/base-sepolia) | up to 0.01 ETH / day | 🟢 none | |
| [L2Faucet](https://l2faucet.com/) | Varies | 🤖 WebAuthn device attestation | Proves you're a real device instead of checking balance or socials. |

### Arbitrum

| Faucet | Requirements | Notes |
|---|---|---|
| [Alchemy Arbitrum Sepolia Faucet](https://www.alchemy.com/faucets/arbitrum-sepolia) | 🔑 free Alchemy account | |
| [QuickNode Arbitrum Faucet](https://faucet.quicknode.com/) | 💰 0.001 mainnet ETH | |
| [Chainlink Faucet](https://faucets.chain.link/arbitrum-sepolia) | 🔑 wallet connect | |
| [L2Faucet](https://l2faucet.com/) | 🤖 WebAuthn device attestation | |

### Optimism

| Faucet | Requirements | Notes |
|---|---|---|
| [Alchemy Optimism Sepolia Faucet](https://www.alchemy.com/faucets/optimism-sepolia) | 🟢 none | One of the few genuinely frictionless L2 faucets. |
| [Superchain Faucet](https://console.optimism.io/faucet) | 🔑 account + 💰 mainnet balance check | Official OP Foundation faucet, also covers other OP Stack chains (Unichain, Mode, etc). |
| [Chainlink Faucet](https://faucets.chain.link/optimism-sepolia) | 🔑 wallet connect | |

### Polygon

Polygon retired Mumbai in 2024. **Amoy is the only supported PoS testnet now** — if a tutorial mentions "Mumbai," it's outdated.

| Faucet | Requirements | Notes |
|---|---|---|
| [Alchemy Polygon Amoy Faucet](https://www.alchemy.com/faucets/polygon-amoy) | 0.5 POL/day (0.2 without login) | 🔑 optional Alchemy account for the higher tier |
| [Chainlink Amoy Faucet](https://faucets.chain.link/polygon-amoy) | 🔑 wallet connect | |
| [QuickNode Polygon Faucet](https://faucet.quicknode.com/polygon/amoy) | 💰 mainnet balance | |
| [Official Polygon Faucet](https://faucet.polygon.technology/) | 🟢 none | Polygon Labs' own faucet, no login required. |

### zkSync / Linea / Scroll

| Faucet | Chain | Requirements |
|---|---|---|
| [Chainstack zkSync Faucet](https://chainstack.com/faucets/) | zkSync Sepolia | 🔑 Chainstack API key |
| [Linea Sepolia via Chainlink](https://faucets.chain.link/linea-sepolia) | Linea Sepolia | 🔑 wallet connect |
| [GetBlock Scroll Faucet](https://getblock.io/faucet/) | Scroll Sepolia | 🔑 free account |

---

## Solana

Solana has no mainnet faucet — real SOL must be bought. **Devnet** is what application developers use; **Testnet** is for validator operators stress-testing protocol releases and resets more often.

| Faucet | Network | Requirements | Notes |
|---|---|---|---|
| [Official Solana Faucet](https://faucet.solana.com/) | Devnet | 🐙 optional GitHub sign-in for a higher limit | Base limit is roughly 2 requests / 8h; without GitHub you'll hit it fast. |
| [`solana airdrop` CLI](https://solana.com/developers/cookbook/development/airdrops-and-faucets) | Devnet | 🟢 none, just the CLI | Best for CI — reuse one funded keypair instead of hammering a web faucet every run. |
| [QuickNode Solana Faucet](https://faucet.quicknode.com/solana/devnet) | Devnet | 🔑 wallet connect | One drip / 12h. |
| [Chainstack Solana Faucet](https://chainstack.com/solana-faucet/) | Devnet | 🔑 Chainstack API key | Top-up model — won't over-fill a wallet near the cap. |

---

## BNB Smart Chain

Chain ID `97` (BSC Testnet). tBNB has no monetary value.

| Faucet | Drip | Requirements | Notes |
|---|---|---|---|
| [Official BNB Chain Faucet](https://www.bnbchain.org/en/testnet-faucet) | up to 0.1 tBNB / 24h | 🤖 captcha | One request per 24h covers all supported tokens (also drips BEP-20 test BTC, ETH, USDC, USDT). No mainnet balance required by the official faucet itself. |
| [QuickNode BNB Faucet](https://faucet.quicknode.com/binance-smart-chain/bnb-testnet) | 0.01 tBNB / 12h | 💰 0.001 mainnet ETH | Multi-chain dashboard, same login as their other faucets. |
| [Chainlink BNB Faucet](https://faucets.chain.link/bnb-chain-testnet) | Varies | 🔑 wallet connect | |
| [Chainstack BNB Faucet](https://faucet.chainstack.com/bnb-testnet-faucet) | tops up to 0.5 BNB | 💰 0.08 mainnet ETH + mainnet transaction history | Stricter anti-bot check than most — checks the address isn't freshly created. |
| [BNB Chain Discord/Telegram bot](https://docs.bnbchain.org/bnb-smart-chain/developers/faucet/) | up to 0.3 tBNB / day | 🟢 none, just message the bot | Manual fallback when the web faucet is dry. |

> ⚠️ Be skeptical of random "BNB faucet 2026" blog posts pushing unfamiliar third-party sites — several low-quality SEO pages surfaced in research for this list with padded, AI-generated filler content. Stick to the official faucet or the well-known infra providers above.

---

## Avalanche

### Fuji (C-Chain, chain ID `43113`)

| Faucet | Drip | Requirements | Notes |
|---|---|---|---|
| [Official Avalanche Faucet (Core)](https://core.app/tools/testnet-faucet/) | up to 2 AVAX | 💰 any mainnet AVAX balance, **or** 🔑 a Guild.xyz-issued coupon if you have none | Largest single drip, but the "Request" button is reported to sit disabled for wallets that fail the mainnet-balance check. |
| [Chainlink Fuji Faucet](https://faucets.chain.link/fuji) | Varies | 🔑 wallet connect | Also drips testnet LINK. |
| [QuickNode Avalanche Faucet](https://faucet.quicknode.com/avalanche/fuji) | Varies / 12h | 🐦 optional tweet doubles the drip | |
| [thirdweb Fuji Faucet](https://thirdweb.com/avalanche-fuji) | 0.01 AVAX/day | 🟢 none | Smaller drip, no signup or mainnet balance required. |

---

## Fantom / Sonic

> ⚠️ **Fantom rebranded to Sonic in 2024–2025.** The mainnet token is now `S`, not `FTM` (1:1 migration), and the current testnet is called **Sonic Blaze Testnet**, not "FantomTestnet" as in older lists. Sonic Labs has said the legacy Fantom Opera network will keep running at least through the end of 2026, but new projects should target Sonic.

| Faucet | Network | Requirements | Notes |
|---|---|---|---|
| [Sonic Blaze Testnet Dashboard Faucet](https://docs.fantom.foundation/fantom-sonic/tutorials/claim-builders-testnet-ftm) | Sonic Blaze | 🔑 connected wallet | 10 tokens per request, up to 5 claims/day per token. |
| [Chainlink Fantom Testnet Faucet](https://faucets.chain.link/fantom-testnet) | Fantom Opera Testnet (legacy) | 🔑 wallet connect | Legacy chain — confirm you actually need Opera and not Sonic before using. |
| [thirdweb Sonic Faucet](https://thirdweb.com/fantom-sonic-builders-testnet) | Sonic Blaze | 🟢 none | 0.01 FTM/day, no login. |

---

## TRON

| Faucet | Network | Requirements | Notes |
|---|---|---|---|
| [TRON Shasta Faucet](https://shasta.tronex.io/) | Shasta testnet | 🟢 none | Older, primary TRON testnet. |
| [TRON Nile Faucet](https://nileex.io/join/getJoinPage) | Nile testnet | 🟢 none | Community-run, closer to current mainnet parameters than Shasta. |

---

## NEAR

| Faucet | Drip | Requirements | Notes |
|---|---|---|---|
| [NEAR Docs built-in faucet](https://docs.near.org/getting-started/faucet) | Small NEAR amount | 🟢 none | Official, native-NEAR only. |
| [near-faucet.io](https://near-faucet.io/) | Varies | 🤖 captcha | Also supports fungible testnet tokens (USDT-equivalent, etc), not just NEAR. |
| [Stakely NEAR Faucet](https://stakely.io/faucet/near-near) | Varies | 🤖 captcha + 🐦 tweet | |

---

## Tezos

> ⚠️ Tezos test networks are **short-lived and rotate with protocol upgrades** — a network that's live today may be wound down within months. **Ghostnet** is the long-running, centrally-managed testnet meant to track Mainnet, but Tezos docs note active users are being migrated toward a successor called **Shadownet**. Always check [teztnets.com](https://teztnets.com/) for the current recommended network before relying on a faucet URL.

| Faucet | Requirements | Notes |
|---|---|---|
| [Official teztnets.com faucet](https://teztnets.com/) | 🟢 none | Central hub — lists faucet links for every currently-active test network. |
| [Ghostnet Faucet](https://faucet.ghostnet.teztnets.com/) | 🟢 none | Paste a public key hash to receive tez. |

---

## Algorand

| Faucet | Requirements | Notes |
|---|---|---|
| [Algorand TestNet Dispenser](https://bank.testnet.algorand.network/) | 🔑 Google sign-in + 🤖 reCAPTCHA | Official dispenser. |
| [AlgoKit Dispenser API](https://dev.algorand.co/concepts/accounts/funding/) | 🔑 API access token | Programmatic option for CI — auto-tops-up an account below a threshold rather than a manual claim. |

---

## Cardano

Cardano has two active public testnets — **Preview** and **Pre-Production (Pre-Prod)** — which are separate networks, not tiers of the same one. Pick the one your tooling targets.

| Faucet | Networks covered | Requirements | Notes |
|---|---|---|---|
| [Official Cardano Testnets Faucet](https://docs.cardano.org/cardano-testnets/tools/faucet) | Preview, Pre-Prod | 🟢 none for a standard claim; 🔑 optional API key for higher allocations | Also supports requesting a delegation to a stake pool for SPO testing, not just a plain balance top-up. |

---

## XRP Ledger

| Faucet | Requirements | Notes |
|---|---|---|
| [XRPL.org Testnet Faucet](https://xrpl.org/resources/dev-tools/xrp-faucets) | 🟢 none | Official; also has a separate Devnet faucet for bleeding-edge amendments not yet on Testnet. |

---

## Aurora

Aurora is an EVM compatibility layer on top of NEAR.

| Faucet | Requirements | Notes |
|---|---|---|
| [Aurora Testnet Faucet](https://aurora.dev/faucet) | 🟢 none | Official. |
| [Triangle Aurora Faucet](https://faucet.triangleplatform.com/) | 🟢 none | Small drip, part of the Triangle multi-chain faucet. |

---

## Cronos

| Faucet | Requirements | Notes |
|---|---|---|
| [Cronos Testnet Faucet](https://cronos.org/faucet) | 🟢 none | Official, from the Cronos team. |

---

## Harmony

| Faucet | Requirements | Notes |
|---|---|---|
| [Harmony Testnet Faucet](https://faucet.pops.one/) | 🟢 none | Community-run; the old "Harmony DevNet" referenced in older lists is no longer a distinct target — Testnet is the active one. |

---

## Fuse

| Faucet | Drip | Requirements | Notes |
|---|---|---|---|
| [thirdweb Fuse Sparknet Faucet](https://thirdweb.com/fuse-sparknet/faucet) | Varies / 24h | 🟢 none | |

---

## Moonbeam

| Faucet | Requirements | Notes |
|---|---|---|
| [Moonbase Alpha Faucet (via Element/Discord)](https://docs.moonbeam.network/builders/get-started/networks/moonbase/) | 🟢 none, request via Discord/Element chat | No standalone web form — token requests go through the Moonbeam community chat. Check current docs for the exact channel, as this has moved before. |

---

## Energy Web

| Faucet | Requirements | Notes |
|---|---|---|
| [Energy Web Volta Faucet](https://voltafaucet.energyweb.org/) | 🟢 none | Official, PoA testnet for energy-sector dApp/DID testing. |
| [thirdweb Volta Faucet](https://thirdweb.com/energy-web-volta-testnet) | 🟢 none | 0.01 VT/day. |

---

## Neon EVM

Neon is an EVM-compatibility layer running on Solana.

| Faucet | Requirements | Notes |
|---|---|---|
| [Neon EVM Devnet Faucet](https://neonfaucet.org/) | 🟢 none | Official. |

---

## Multi-chain faucets (one-stop shops)

Useful if you're jumping between several testnets and don't want a dozen tabs open.

| Faucet | Chains covered | Requirements | Notes |
|---|---|---|---|
| [Alchemy Faucets](https://www.alchemy.com/faucets) | Sepolia, Hoodi, Base, Arbitrum, Optimism, Polygon Amoy, Starknet, Monad | 🔑 free account (some networks work without) | Best single source if you already use Alchemy RPCs. |
| [QuickNode Multi-Chain Faucet](https://faucet.quicknode.com/) | 15+ EVM chains + Solana | 💰 mainnet balance on most chains | One drip per network every 12h. |
| [Chainlink Faucets](https://faucets.chain.link/) | 30+ EVM testnets | 🔑 wallet connect | Also drips testnet LINK on supported chains. |
| [Chainstack Faucets](https://chainstack.com/faucets/) | Sepolia, Hoodi, Base, Solana, BNB, zkSync, Monad, Polygon Amoy and more | 🔑 Chainstack API key | Supports an API for automated top-ups. |
| [thirdweb Faucets](https://thirdweb.com/faucets) | 100+ EVM chains including most of the smaller networks above (Fuse, Aurora, Energy Web, Fantom/Sonic) | 🟢 none on most chains | The most complete no-login coverage for long-tail EVM testnets; drips are small (~0.01 native token/day). |
| [Triangle Faucet](https://faucet.triangleplatform.com/) | 40+ chains including Algorand, Cardano, Aptos, Sui, TRON, Stellar | 🟢 none | Good for non-EVM chains most multi-chain faucets skip. |
| [L2Faucet](https://l2faucet.com/) | Base, Arbitrum, Optimism (Sepolia variants) | 🤖 WebAuthn device attestation | No socials, no mainnet balance — proves you're a real device instead. |
| [PoW Faucet (pk910.de)](https://sepolia-faucet.pk910.de/) | Sepolia, Hoodi, Ephemery | 🤖 proof-of-work | Fully open source, self-hostable ([repo](https://github.com/pk910/PoWFaucet)). |

---

## ⚠️ Deprecation Watch

Testnets get shut down or rebranded constantly and tutorials never get updated. If a guide points you to any of these, treat it as outdated.

| Network | Status |
|---|---|
| Goerli | Dead. Fully deprecated in 2024, replaced by Sepolia/Holesky. |
| Ropsten | Dead since 2022. |
| Rinkeby | Dead since 2024. |
| Kovan | Dead since 2022. |
| Ethereum Kiln (ETH2 beta testnet) | Dead — was a pre-Merge staking testnet, purpose obsolete since the Merge. |
| Polygon Mumbai | Dead since 2024. Use Polygon Amoy. |
| Holesky | Being phased out in favor of Hoodi for staking/validator testing. |
| Arbitrum Rinkeby / Arbitrum Goerli | Dead, tied to the Ethereum testnets they inherited from. Use Arbitrum Sepolia. |
| Fantom "FantomTestnet" (Opera legacy) | Being superseded by **Sonic Blaze Testnet** following the Fantom→Sonic rebrand. Opera network itself is slated to keep running only through end of 2026. |
| Harmony DevNet | No longer listed as a distinct network in current Harmony docs — Testnet is the one that's actually maintained. |
| **Sepolia** | **Live, but scheduled for retirement ~September 30, 2026.** Still the default for dApp testing today. |
| Tezos protocol test networks (Ithacanet, Jakartanet, Oxfordnet, etc.) | By design, short-lived — each retires within months of the next protocol upgrade. Only Ghostnet (and its planned successor, Shadownet) are meant to be relied on long-term. |

---

## Contributing

Found a dead link, a wrong requirement, or a faucet that deserves a spot? PRs welcome. Please include:

1. The faucet URL
2. What network it's for
3. What it actually demands (mainnet balance amount, login type, social post, etc.) — test it yourself before submitting
4. Drip amount and rate limit, if known

Keep entries factual. No referral links, no faucets that ask for a private key or seed phrase (that's not a faucet, that's a scam), no faucets that require KYC for testnet tokens.

## License

[MIT](LICENSE)
