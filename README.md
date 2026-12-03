# THE ORDER — Community Platform

Pre-launch Solana community portal hosted on GitHub Pages.

## Current environment

- Website: https://sagmanchristophe.github.io/THE-ORDER-website/
- Member dashboard: https://sagmanchristophe.github.io/THE-ORDER-website/app.html
- Backend: Supabase project in Frankfurt (EU)
- Blockchain: Solana mainnet read-only data
- Frontend hosting: GitHub Pages

## Wallet roles

- Founder Authority wallet: designated for founder authentication and administration only.
- Creator / Revenue wallet: Pump.fun creator wallet; displayed as a public-chain wallet balance.
- These wallets are separate from any future public treasury wallet. A creator wallet balance must never be represented as treasury funds.

The website never requests or stores a wallet seed phrase or private key. Founder verification uses a one-time Phantom message signature. A founder session is time-limited and does not authorize a blockchain transaction.

## Backend services

Supabase Edge Functions currently deployed:

- `founder-wallet-auth`: creates one-time challenges, verifies the founder's Ed25519 message signature, issues a short-lived session and validates that session.
- `founder-dashboard`: requires a valid founder session and returns founder-only dashboard data plus a read-only creator-wallet SOL balance.
- `public-dashboard`: returns the limited public token configuration and treasury-division descriptions.

Private accounting tables live in the `app_private` schema. The service-role key is used only inside Edge Functions and must never be added to website source code.

## Current implementation status

### Working / implemented

- Founder wallet challenge and signature verification.
- Time-limited founder session and session restoration.
- Server-side founder dashboard snapshot.
- Public project-status snapshot.
- Creator wallet SOL balance lookup through Solana mainnet RPC.
- Founder revenue summary grouped by asset, using verified revenue events only.
- Treasury division ledger summaries grouped by asset.
- Recent administrative audit-log display.
- Public treasury and creator wallet are explicitly distinguished.

### Not yet launch-ready

- No THE ORDER mint address has been configured or verified on-chain.
- 1,000,000,000 is a planned supply value, not a verified minted supply.
- No separate public treasury wallet has been designated or funded.
- No verified revenue events or ledger entries have been recorded yet.
- Allocation planner is a local-device draft only.
- Missions and points are local beta previews only.
- Withdrawals and transfers remain disabled.
- Passive rewards and staking remain disabled.
- Full browser-to-Edge-Function end-to-end testing and live wallet signing tests remain outstanding.

## Release safeguards

Do not enable withdrawals, transfers, staking, rewards, or token allocation execution until the complete workflow has been tested. Any on-chain transaction must be explicitly reviewed and signed by the wallet owner in Phantom. Do not put private keys, recovery phrases, service-role keys, or other secrets in GitHub Pages source.

Before token launch, confirm the actual mint address, decimals, supply, creator holdings, liquidity, authority settings, token allocation decisions, and the legal/compliance requirements that apply to the project.

## Phantom mobile browser support

Phantom's current mobile support guidance states that dApp connections on mobile work inside Phantom's in-app browser, not Safari or Chrome on iOS/Android. Desktop users can connect through the Phantom browser extension. See [Phantom's connection guidance](https://help.phantom.com/articles/how-to-connect-phantom-to-a-dapp-29995498642195).

## Development principle

This repository is a pre-launch beta. UI labels must accurately distinguish implemented functionality from previews and disabled features. Never display accounting allocations as actual wallet balances or planned token supply as minted supply.
