---
name: vesting-unlock-calendar
description: Builds a month-by-month calendar of when locked team, investor and treasury tokens unlock, sizes each unlock against circulating supply and trading volume, and checks the stated vesting schedule against vesting contracts on chain. Use when someone asks "when do the tokens unlock", "how big is the next token unlock", "cliff and vesting schedule", "token unlock calendar", "investor unlock dates", or worries about new supply hitting the market.
license: MIT
---

# Token Unlock Calendar: Vesting Schedule, Cliff and Unlock Size

Most new tokens launch with a small share of supply trading and the rest locked for insiders, the treasury and future rewards. Those locks end on a schedule. This skill turns the schedule into a dated table so the user can see each wave of new supply coming, how large it is compared with what already trades, and whether the chain agrees with what the project published. An unlock is not a sale. It only means the holder can sell.

## Gather the terms

For each allocation bucket, collect from the project's official documentation and, where possible, the vesting contracts:

- Total tokens in the bucket.
- The start date the schedule counts from. This is usually the token generation event (TGE), the date the token first existed or first traded. Confirm which.
- Amount released at the start, if any.
- Cliff length: months with no release.
- Whether anything releases at the end of the cliff in one lump.
- Vesting length after the cliff, and the step (daily, monthly, quarterly, or continuous per block).

Write each rule down exactly as published, with the link and the date you read it. If two official pages disagree, record both and ask the team which one is current.

## Turn rules into rows

Work in calendar months from the start date. For a linear schedule:

```text
per_step = (bucket_total - start_release - cliff_release) / number_of_steps
```

Hypothetical example, only to show the method. Investors hold 200,000,000 tokens. Nothing at TGE, a 12-month cliff, then monthly release over 24 months, no lump at the cliff.

- Months 1 to 12: 0 per month.
- Months 13 to 36: 200,000,000 / 24 = 8,333,333.33 per month. Round each step down and let the last step take the remainder, as most vesting contracts do, so the column sums to exactly 200,000,000.
- After month 36: fully unlocked.

Now a different design with the same total: 10% at the end of the cliff and the rest monthly over 24 months. Month 12 then releases 20,000,000 at once, and each later month releases 180,000,000 / 24 = 7,500,000. Same total, a very different first unlock. This is why the exact wording matters.

Build one row per month and one column per bucket, then a total column and a running circulating supply.

```text
month, date, team, investors, treasury, rewards, total_new, circulating_after, new_as_pct_of_circulating
```

A small script or spreadsheet is fine. Show the formulas so the user can rerun it when terms change.

## Size each unlock

Raw token counts mean little. For each month compute:

- **New supply as a percent of circulating supply before the unlock.** A month that adds a large share of what already trades is a month to mark.
- **Unlock value at today's price, divided by average daily trading volume.** This shows how many days of normal volume the unlock equals. Use a 30-day average from more than one source, and remember that reported volume can be inflated (see [trading-volume-check](../trading-volume-check/SKILL.md)).
- **Who receives it.** Investors who bought far below today's price have a different incentive from a team on a long contract or a rewards pool paid out slowly to many users.

Do not turn these into a price forecast. Markets often price known unlocks in advance, and some holders never sell. Say what the numbers are and leave it there.

## Check the chain

Published schedules are promises. Where vesting is enforced by a contract, the contract is the truth.

- Find the vesting or lock contracts, either from the docs or by looking at the largest holders on the token's explorer page (see [holder-concentration-check](../holder-concentration-check/SKILL.md)).
- Read the contract's public view functions or verified source for beneficiary, start, cliff, duration and released amount. Do this read-only. Never connect a wallet or use a write function.
- Compare with the published terms. Note any bucket that is not in a contract at all and simply sits in a team or foundation wallet. That bucket is locked only by trust.
- Watch for large transfers out of vesting contracts to exchange deposit addresses after past unlocks. That is evidence of how past recipients behaved, not proof of what the next one will do.

## Traps

- Counting months from today instead of from the start date.
- Missing a lump release at the cliff.
- Forgetting buckets that are "unlocked but held", such as a treasury that can spend at any time. They are not on the calendar but they are supply.
- Assuming the schedule cannot change. Governance votes and team decisions have extended or shortened schedules on many projects. Note who has the power to change it.
- Using data aggregator unlock pages without checking them against the documents and the chain. They are useful leads, not sources.

## What to deliver

A dated calendar table, a short list of the largest unlock months with their size against circulating supply and against volume, a note on which buckets are enforced on chain and which rest on trust, and a list of anything unconfirmed. State that unlocks show possible selling, not certain selling, and that the user decides what to do with the information.
