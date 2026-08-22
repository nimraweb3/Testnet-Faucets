# Contributing

Thanks for helping keep this list accurate. Faucets change their rules constantly — a list like this is only as good as its last update.

## Adding a faucet

1. Fork the repo and add your entry to the right table in `README.md`, in alphabetical order within its section.
2. Test the faucet yourself first. Don't add something you found in another list without verifying it still works.
3. Fill in every column:
   - **Faucet** — name, linked to the actual faucet page (not a homepage or blog post)
   - **Drip** — amount and reset window, e.g. `0.1 ETH / 24h`
   - **Requirements** — use the legend icons (🟢 🔑 💰 🐦 🤖 🐙 ⏳ ⚠️) plus a short plain-English description
   - **Notes** — anything a first-time user should know (delivery delay, quirks, whether it stacks with other faucets)
4. Open a PR with a one-line description of what you added or changed.

## Reporting a dead or changed faucet

Open an issue with:
- The faucet URL
- What's wrong (dead link, new requirement, changed drip amount, now asks for KYC, etc.)
- Screenshot if it's a UI change

## What won't get merged

- Faucets that ask for a seed phrase or private key
- Faucets that require KYC for testnet tokens
- Referral or affiliate links
- Entries for testnets that are already shut down (see the Deprecation Watch table) unless you're adding them *to* that table
