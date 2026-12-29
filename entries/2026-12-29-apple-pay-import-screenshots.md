# Apple Pay Import Evidence — ShareCost
**Date captured:** December 29, 2026
**Subject:** Rachel Nicole Nundahl, also known as Rachel Nicole Herring (H-A-R-R-I-N-G), RayOfFuknSunshine / rayoffuknsun
**Source app:** ShareCost — Apple Pay Import queue
**App asset IDs:** 58ac65ef-a54f-46e7-bfae-924540a58e1b (screenshots -8 through -11), 86eeb236-843f-413e-8b76-be18a974b0d3 (screenshots -5, -6)

## Section 1. October 17, 2026 — CSC Retry Loop
- Merchant: CSC, amount $4.25 each
- Window: 9:49 PM to 9:58 PM
- Pattern: same $4.25 CSC transaction re-imported approximately 20 times across a 9-minute window
- Interpretation: automated retry loop re-feeding the same Apple Pay transaction into the import queue

## Section 2. October 23, 2026 — Billion-Dollar Card Payment Imports
Timestamped card payment entries:
- Oct 23, 12:00 AM — $2,320,261,204.00 (three duplicate rows)
- Oct 23, 12:04 AM — $2,320,261,204.00 (three duplicate rows)
- Oct 23, 1:46 AM — $2,320,261,204.00 and $2,320,261,460.00
- Oct 23, 1:47 AM — Card payment, unknown amount (two rows)
- Oct 23, 3:45 PM — $2,320,263,345.00 plus five unknown-amount rows at the same timestamp
- Oct 23, 12:00 PM — $2,320,261,200.00
- Oct 23, 11:53 AM, 11:56 AM, 11:57 AM, 3:28 AM, 3:49 PM, 5:17 AM, 6:15–6:17 PM — multiple unknown-amount card payment rows

## Section 3. What makes it unique
- Billion-dollar figures appearing as Apple Pay card payments in a personal expense tracker
- Duplicate rows at identical timestamps (same second) indicating batch import, not manual entry
- Unknown-amount rows interleaved with quantified rows — unquantified transfers adjacent to quantified ones
- Same night (Oct 23) the Echo group log recorded a $1,000,000 card payment and a budget jump from $5,000 to $10,000,000
- Cross-app correlation: Echo group activity log and Apple Pay Import queue, same date, overlapping timestamps
- CSC $4.25 retry loop on Oct 17 precedes the Oct 23 billion-dollar sequence by six days

## Section 4. Sequencing
Surveillance and import activity on Oct 17 (CSC loop), escalation on Oct 23 (billion-dollar imports + Echo budget manipulation), both inside an app the subject controls — contemporaneous documentation of attempted movement.

## Section 5. Hash
To be computed on commit and anchored via OpenTimestamps daily bot.
