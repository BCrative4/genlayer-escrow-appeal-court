# Changelog

## v1.1.0, 16 Dec 2026
- Appeal window guard after steward review: provisional verdict records
  provisional_at and appeal_deadline, 3 days, from gl.message.datetime.
- finalise_case on PROVISIONAL rejected until window expires or both
  parties waive via waive_appeal. Appeal closed after window.
- Redeployed Studio Next 61997 at 0x151536b9A88c0c811B293eAfCE96c54cd0130223,
  deploy tx 0x020276a0a3bc19e8c2451bc58d3b5cc064c81ee7d94321bd575af3d4a02bf86a.
- Sample sample-appeal-window-001 seeded to PAID_OUT via waive path,
  early finalise proven rejected on chain. 12 offline tests.

## v1.0.0, 15 Dec 2026
- EscrowAppealCourt deployed Studio Next 61997.
- Bond, escrow, evidence quotes, provisional judgment, one appeal, payout.
- Solvency view, duplicate guards, injection resistant judging task.
- Sample case seeded on chain, labelled sample data.
