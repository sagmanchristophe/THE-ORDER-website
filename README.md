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
- No allocation planner or allocation settings are shown during pre-launch; allocation decisions are deferred until actual post-launch purchases and available resources are verified.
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


## Coordinated launch gate (December 2026)

The initial coordinated release is limited to the public website, community onboarding, and a verified Pump.fun token launch. Staking, passive rewards, withdrawals, transfers, and automated treasury payouts are deliberately excluded from the initial launch and remain disabled until their full implementation and security review are complete.

The public homepage reads the safe project snapshot from the `public-dashboard` Edge Function and displays the current token configuration without inventing a mint address or a trading link. The founder Control Room includes a private release checklist covering mint verification, separate treasury designation, exact allocation approval, EU/Belgium regulatory review, and explicit Phantom transaction signing.

**Important EU/Belgium release gate:** do not make a public token offer or promotional trading campaign until the project has obtained advice on the applicable MiCA classification, issuer/offeror requirements, exemptions, white-paper notification and publication, and FSMA procedures. The applicability depends on the actual facts and cannot be determined from the current dashboard. See the [FSMA communication FSMA_2026_02](https://www.fsma.be/sites/default/files/media/files/2026-01/fsma_2026_02_en.pdf) and [MiCA Regulation (EU) 2023/1114](https://eur-lex.europa.eu/eli/reg/2023/1114/oj/eng).


## Flexible allocations and accumulation strategy

The public site and member beta now describe a flexible, post-launch funding model:

- Treasury, staking and rewards allocations are optional; zero allocations are valid.
- The member planner accepts an actual acquired ORDER balance after launch and calculates each entered allocation as a share of the entered position and the planned supply reference.
- The planner is browser-local only. It does not transfer, lock, reserve, or verify tokens on-chain.
- An optional SOL-spent input estimates average acquisition cost from the founder's own entered figures; it is not a chain-verified cost basis.
- Creator fees may be considered for future ecosystem funding and discretionary genuine market purchases after they are collected and verified.
- Automated fee collection, creator-fee reconciliation, buyback execution, and buyback transaction reporting are not implemented. No buyback frequency, amount, or price impact is promised.
- Creator-wallet SOL balance is not a creator-fee ledger and is not automatically a treasury balance.
- Do not announce staking, rewards, or treasury allocations as funded until the corresponding assets are actually reserved/transferred and verified.

These changes are presentation and local planning improvements only. They do not enable live token transfers, staking, payouts, or trading.


## Creator Revenue Engine (founder-only beta)

The founder control room includes a manually operated creator-revenue workflow:

- A submitted Solana transaction signature is checked against finalized mainnet transaction data. The system verifies that the designated creator wallet had a net SOL balance increase and records the receipt as **pending**.
- A pending receipt is excluded from verified revenue until the founder independently checks Pump.fun and explicitly attests that the transaction is a creator-fee receipt. A wallet balance increase alone is never treated as proof of Pump.fun origin.
- Verified SOL receipts are tracked separately from the live wallet balance. Purchase capacity is limited by verified net revenue, the configured operating reserve, the current creator-wallet balance, and existing open purchase previews.
- Purchase proposals can be previewed and approved for planning. Approval does **not** sign or send a transaction. Automated buybacks, swap execution, transfers and payouts remain disabled.
- Every reserve change, receipt and proposal action is recorded in the administrative audit log.

The current default operating reserve is 0.05 SOL and can be changed by the verified founder. Review this value before relying on any purchase preview. The engine is not an automatic Pump.fun fee collector; it currently requires the founder to submit and attest each receipt. A live ORDER purchase workflow requires a launched token mint, separate transaction simulation, independent review and explicit wallet signing before it can be enabled.
