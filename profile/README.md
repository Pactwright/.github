# Pactwright

Escrow and verifiable settlement for AI-agent purchases on Stellar. The money moves only when delivery is proven, and it comes back when it isn't.

## The problem

An AI agent can already buy something. [x402](https://developers.stellar.org/docs/build/agentic-payments/x402) works on Stellar today: the seller answers `402 Payment Required`, the agent pays in USDC, retries, and gets the resource. The protocol stops there. If the delivery is wrong, partial, or never arrives, the payment is gone. "Delivered" means whatever the seller's server says it means, a refund depends on the seller's goodwill, and a seller or a judge who goes quiet can hold the funds indefinitely. An agent has no one to call.

Pactwright puts the rules for getting money back inside the payment. A purchase is opened as a *pact*: the buyer's cap is locked, the condition for "delivered correctly" is frozen before anything is paid, and the payout is decided against that frozen condition.

## How the repos divide the work

A purchase by an agent can fail in two ways, and each needs different machinery:

- The money has already left. Off-chain bookkeeping cannot reverse a settled payment; only the ledger can hold the funds and decide afterwards. So escrow, deadlines and release rules live in a Soroban contract.
- Nobody can say whether the delivery was right. Code alone cannot settle that. It needs a condition written down before payment, something that reads the delivery against that condition afterwards, and a record of the judgement that a third party can re-check without trusting the judge.

Each repo owns one layer:

| Tier | Repo | Owns | Status today |
|---|---|---|---|
| 1. Hold the money | [`Pactwright-contracts`](https://github.com/Pactwright/Pactwright-contracts) | The `pact` escrow contract: cap, frozen condition hash, two deadlines, one verdict per pact, metered pacts, release | Deployed on testnet; 90 tests, eight invariants each enforced by a named test |
| 2. Judge the delivery | [`Pactwright-Kit`](https://github.com/Pactwright/Pactwright-Kit) `services/verifier` | A model reads the evidence, deterministic rules decide, every verdict is a signed envelope anyone can re-verify | Hosted on testnet; 29/29 on the labelled real-model eval set |
| 3. Pay and get paid | [`Pactwright-Kit`](https://github.com/Pactwright/Pactwright-Kit) | `@pactwright/core`, agent/seller/contracts-client packages, seller middleware, MCP tools and CLI, the facilitator's `pact` scheme | 418 passing tests; the whole flow runs as real testnet transactions nightly |
| 4. Prove it afterwards | [`Pactwright-studio`](https://github.com/Pactwright/Pactwright-studio) · [`pactwright-evidence`](https://github.com/Pactwright/pactwright-evidence) | Studio indexes contract events, batches receipts into a Merkle tree and anchors the root on-chain; the evidence store is what the verifier read | Both live on testnet; a pact page and its receipt are public |

There are two modes. M0 is an exact refund through the seller's own `RefundVault`, for cheap high-volume calls from a seller you already trust. M2 is the escrow contract above, for everything else. `upto`/M1 is not implemented and will not be, because a partially-agreed payout has no honest settlement rule.

Nothing here asks you to trust Pactwright: there is no admin path to pact funds, the verifier named in a pact can sign a verdict but cannot move anything, and the buyer trusts that one key and nobody else.

## What has been measured

Every figure below is recorded in a file in the repo it came from.

- On 2026-10-29 every MVP scenario ran end to end on Stellar testnet: 18 of 18 transactions succeeded, including two complete x402 purchases through the hosted facilitator, and M2 pacts that opened, took a verdict, then settled or released. The full table with per-step transaction links is in the [Testnet evidence section of `Pactwright-Kit`](https://github.com/Pactwright/Pactwright-Kit#testnet-evidence), and the machine-readable report is `e2e/testnet/results/2026-10-29.json`.
- The hosted verifier judged a real purchase with its real model (Google `gemini-3.5-flash-lite`) and the contract accepted its signature: `open` at ledger 5453755, `record_verdict` of ALLOW 1 USDC at 5453761 (`0225f78b…`), `settle` at 5453762 (`1f4ab38c…`). The script that drove it never held the verifier key, so the signature the contract accepted could only have come from the verifier.
- Real-model accuracy is 29/29 on the labelled `document.translation` case set through the full pipeline ([run 40897633766](https://github.com/Pactwright/Pactwright-Kit/actions/runs/40897633766)). That is one condition kind, one model and one provider, so read it as the size of the eval, not as a general accuracy claim.
- A refund has been signed by a HashiCorp Vault transit key (`fcb0d7a8…`), so the seller's signing key never left the KMS.
- OpenSSF Scorecard on Kit `main` is 6.4/10 as of 2026-10-30, up from 4.7 the same day. Pinned-Dependencies, Token-Permissions and Security-Policy are 10; Code-Review is 0 because branch protection requires a review but `enforce_admins` is off, so the org's own merges bypass it.

What is not known or not done yet:

- The per-delivery readings in the e2e table are fixtures, so those verdicts exercise the rules and the signing, not model judgement.
- Nothing is published to npm.
- There is no pubnet deployment, no pubnet facilitator and no third-party audit.
- The verifier is a single service with a single key.

## Documentation

The docs are at [pactwright.github.io/docs](https://pactwright.github.io/docs/): the contract reference, the agent and seller guides, the verifier's operations and key-handling doc, the facilitator hardening notes, and the security model.

- Contract reference and deployment addresses: [pactwright.github.io/docs/reference/contract/](https://pactwright.github.io/docs/reference/contract/) · [`DEPLOYMENTS.md`](https://github.com/Pactwright/Pactwright-contracts/blob/main/DEPLOYMENTS.md)
- Live testnet pages: [Studio](https://pactwright-studio.vercel.app) · [verifier `/health`](https://pactwright-verifier.vercel.app/health) · [facilitator `/supported`](https://pactwright-facilitator.vercel.app/supported)
- The `pact` contract on the explorer: [CDUXJJUNYF…FEV6](https://stellar.expert/explorer/testnet/contract/CDUXJJUNYFILEYHE3LITANJEKCDFERNAABOSG75OWATFVM776BCMFEV6)

Pactwright is written for people building agents that have to spend money they can't claw back. If that is you, start with the [Kit's overview](https://github.com/Pactwright/Pactwright-Kit#overview) and then the contract's [step-by-step purchase walkthrough](https://github.com/Pactwright/Pactwright-contracts/blob/main/docs/OVERVIEW.md#a-purchase-step-by-step).

## Contributing

Each repo runs its own issue tracker, and each repo's `ROADMAP.md` is its source of truth: phases, task IDs, dependencies, and an update log with the commit or PR that moved each one. A pull request that doesn't touch `ROADMAP.md` fails the `roadmap-check` job, which catches most new contributors. Read `ARCHITECTURE_ESSENTIALS.md` first. It states the rules a change must not break: no admin path to pact funds, two modes, two deadlines, one attestation per pact, hashing in exactly one file per language, and amounts as `i128` stroops on-chain and decimal strings in TypeScript.

- Open issues: [Pactwright-Kit](https://github.com/Pactwright/Pactwright-Kit/issues) · [Pactwright-contracts](https://github.com/Pactwright/Pactwright-contracts/issues) · [Pactwright-studio](https://github.com/Pactwright/Pactwright-studio/issues)
- Core-team-only paths: `lifecycle.rs`, `verdict.rs`, `meter.rs`, `hashing.rs`, `services/verifier/src/sign.ts`, and the facilitator's `pact` scheme validation.
- Vulnerabilities: report privately through each repo's [SECURITY.md](https://github.com/Pactwright/Pactwright-Kit/security/policy), never in a public issue.

## Community

[Discord](https://discord.com/invite/CpgrrhPeC) · [Telegram](https://t.me/Pactwright)
