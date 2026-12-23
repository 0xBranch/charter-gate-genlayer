# CharterGate

DAO / grants charter compliance judged clause-by-clause by GenLayer
validator consensus against a charter frozen on-chain.

**Live contract (Studio Next, chain 61997):** `0xcd4D5B3A26d8c0ee3093F4b8205E06943039501C`
([explorer](https://explorer-studio-dev.genlayer.com/address/0xcd4D5B3A26d8c0ee3093F4b8205E06943039501C))

## Problem
A DAO charter or grants policy only constrains spending if someone checks
each proposal against it. In practice the same insiders who wrote the
proposal also interpret the charter, and "compliant" quietly stretches.

## How it works
1. **Register a charter** — one clause per line (max 12), frozen on-chain.
2. **Review a proposal** — validators fetch the proposal page live and label
   every clause COMPLIANT / VIOLATION / UNCLEAR with a note. The contract
   deterministically derives the verdict: any VIOLATION → REJECTED, else
   any UNCLEAR → NEEDS_CLARIFICATION, else APPROVED.
3. **Challenge once** — the proposer may submit new evidence for a re-judge,
   then **finalize**. Final verdicts are a permanent, neutral record any
   treasury or grants tool can read before releasing funds.

Validators must agree on the verdict label; per-clause findings are stored
as evidence. Proposal content is fenced as untrusted data against prompt
injection. The contract records compliance; it does not custody funds.

## Verified on-chain
- Deploy tx `0x9c3bc02c28668903c5eca7efb5589009fb32a5976b36b9131bc51b5ad86b8cae` (ACCEPTED)
- Charter #1 registered; proposal review of https://www.genlayer.com → **NEEDS_CLARIFICATION** (0 COMPLIANT / 0 VIOLATION / 3 UNCLEAR), finalized on-chain

## Files
- `contract.py` — the intelligent contract (one class, pinned runner)

Hosted Studio state is not guaranteed permanent; the contract can be
redeployed as-is to Studionet/Bradbury from `contract.py`.
