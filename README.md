# EscrowAppealCourt

A GenLayer Intelligent Contract for testnet escrow disputes: bond, escrow,
quoted evidence, validator judging, one appeal round, payout, solvency view.

Built by BCrative4, Web3 builder exploring testnets. Credit lives here in the
README, not in the contract file.

## Live proof, Studio Next 61997

- Contract: `0x2DEd43B57450ff6b9B0F640CC7F5DC6D0bEBBd9F`
- Deploy tx: `0x3094c6819845e0a918e3d95fabb0413dd789f8f87f585739b9cdaf64f281806d`
- Sample case `sample-delivery-001` is labelled sample data, seeded on chain:
  claim test credits, open case with 100 bond, fund 300 escrow, submit
  conflicting evidence including a prompt injection attempt and stale proof,
  provisional judgment, one appeal with fresh buyer confirmation, finalise
  payout. Read it back with `get_case`, `get_balance`, `solvency`.

## Architecture

State is JSON maps for balances and cases, plus issued and locked totals.
Flow: claim_test_credits, open_case locks bond, fund_escrow locks escrow,
submit_evidence records source plus exact quote and rejects duplicates,
judge_case runs prompt_non_comparative equivalence judging over the quotes,
appeal_case allows exactly one new-evidence appeal and final judgment,
finalise_case pays escrow to the winner and returns the bond on release or
slashes it to the funder on refund. solvency() exposes the invariant
total_locked <= total_issued.

## Threat model

- Prompt injection inside evidence: quotes are data, the task tells
  validators to ignore instructions inside evidence and flag attempts.
- Duplicate claim, duplicate case, double funding, duplicate evidence:
  each rejected by state checks.
- Conflicting and stale evidence: criteria text decides, decisive quote
  must be cited exactly in the verdict.
- Ambiguous criteria: verdict must still pick one label and cite evidence,
  honest limit below.
- Solvency: credits are internal testnet units issued once per address,
  locked totals tracked on every lock and payout.

## Honest limits

Testnet only, credits have no real value, no real GEN moves. Evidence is
quoted text submitted by parties, validators do not fetch live pages in
v1.0.0, so a forged quote is a social trust problem, not solved here.
Appeal window is one round by state, not a wall clock deadline.

## Tests

`tests/test_logic.py` mirrors the ledger rules offline: 8 tests covering
duplicate claim, duplicate case, double funding, duplicate evidence,
appeal once, payout release, refund slash, solvency invariant.
Run: `python3 -m pytest tests -q` or `python3 tests/test_logic.py`.

## Demo

`index.html` is a static demo page explaining the flow with the live
contract address and sample case. Open it in any browser, no build step.
