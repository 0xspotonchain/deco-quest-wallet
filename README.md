# deco-quest-wallet

**Sign-only EVM + Solana quest signer.** A dedicated quest wallet that can sign messages for quests but **rejects transaction methods** — it cannot send transactions, approve spenders, or move funds. No secrets in this repo, no mainnet claims.

> **Publishing limitation:** this public repo was created through the GitHub web UI from a cloud browser, which cannot upload the VM ZIP raw source. This README is the public summary; the ZIP delivered in chat is the full source.

## Dedicated quest addresses (public only)

- EVM: `0x49a2E10221b2e3D25225cDbf489Ab728854a36a2`
- Solana: `4CTcWuvNnrRUQVZ5EBh6CZcQcNuEFf28NLPdDT59FviP`

These are dedicated quest addresses. No seed phrase, private key, or secret for them is in this repo or should ever be pasted into a quest site.

## What it does / does not do

- Signs quest messages (sign-in / proof-of-wallet style signatures) on EVM and Solana.
- **Transaction methods are rejected** by design: send-transaction, approvals, and transfers are refused, so a malicious quest page cannot drain anything through this signer.
- Keeps quest activity off any main wallet.

## Step by step

1. Unzip the full-source ZIP delivered in chat (this repo holds the summary only, per the limitation above).
2. Load the signer locally and confirm it shows the dedicated EVM and Solana addresses above.
3. Connect it only to the quest site you intend to use; check the domain before signing anything.
4. Read every signature request: it should be a plain message, never a transaction or approval. If a site asks for a transaction, the signer rejects it — stop there.
5. Complete the quest tasks and confirm the points in the quest UI.
6. Never fund these addresses with real money and never import a main wallet seed into the tool.

## Recorded results

- Liber: **16 pts**
- MovitOn: **25 MOVE**
- Transaction methods: rejected (by design, verified in use)

Points and test tokens are not confirmed rewards; nothing here promises an airdrop or mainnet value.

## Safety

- Sign-only by design; transaction methods rejected.
- No secrets in this repo. Public addresses only.
- No mainnet claims: quest points do not guarantee any reward.

## Links

- Website: https://0xspotonchain.github.io/deco/
- GitHub: https://github.com/0xspotonchain

## Built with Muse

Built with [Muse](https://muse.ai) — invite code `3TPA8I` (Settings > Redeem).
