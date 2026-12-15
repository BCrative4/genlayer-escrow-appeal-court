# EscrowAppealCourt

A GenLayer Intelligent Contract for testnet escrow disputes: bond, escrow,
quoted evidence, validator judging, one appeal round, payout, solvency view.

Built by BCrative4, Web3 builder exploring testnets. Credit lives here in the
README, not in the contract file.

## Live proof, Studio Next 61997

- Contract: `0x151536b9A88c0c811B293eAfCE96c54cd0130223`
- Deploy tx: `0x020276a0a3bc19e8c2451bc58d3b5cc064c81ee7d94321bd575af3d4a02bf86a`
- Sample case `sample-appeal-window-001` is labelled sample data, seeded
  on chain: claim test credits, open case with 100 bond, fund 300 escrow,
  submit conflicting evidence including a prompt injection attempt and
  stale proof, provisional judgment RELEASE_TO_OPENER at provisional_at
  1797373618 with appeal_deadline 1797632818, early finalise rejected and
  state stayed PROVISIONAL, waive_appeal recorded, finalise payout 300 to
  PAID_OUT, solvency issued 1000 locked 0. The sample uses one wallet as
  opener and funder, labelled sample data. Read it back with `get_case`,
  `get_balance`, `solvency`.

## Architecture

State is JSON maps for balances and cases, plus issued and locked totals.
Flow: claim_test_credits, open_case locks bond, fund_escrow locks escrow,
submit_evidence records source plus exact quote and rejects duplicates,
judge_case runs prompt_non_comparative equivalence judging over the quotes
and records provisional_at plus appeal_deadline, 3 days later, from the
deterministic transaction clock gl.message.datetime. appeal_case allows
exactly one new-evidence appeal inside that window and final judgment.
waive_appeal lets each party waive on chain. finalise_case on a
PROVISIONAL case is rejected with APPEAL_WINDOW_OPEN_FINALISE_REJECTED
until the window expires or both parties waive, then it pays escrow to
the winner and returns the bond on release or slashes it to the funder
on refund. solvency() exposes total_locked <= total_issued.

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
v1.1.0, so a forged quote is a social trust problem, not solved here.
Appeal window is a defined 3 day deadline from the provisional verdict, enforced on chain.

## Tests

`tests/test_logic.py` mirrors the ledger rules offline: 12 tests covering
duplicate claim, duplicate case, double funding, duplicate evidence,
early finalise rejected, one party waive not enough, both parties waive
allows payout, window expiry allows payout and closes appeal, appeal
inside window finalises, payout release, refund slash, solvency.
Run: `python3 -m pytest tests -q` or `python3 tests/test_logic.py`.

## Demo

`index.html` is a static demo page explaining the flow with the live
contract address and sample case. Open it in any browser, no build step.
