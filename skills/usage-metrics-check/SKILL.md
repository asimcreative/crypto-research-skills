---
name: usage-metrics-check
description: Checks whether a crypto protocol or network is really used by looking at fees, revenue, active addresses, transactions, total value locked (TVL) and retention, and separates organic use from activity paid for by token incentives, airdrop farming or double counting. Use when someone asks "does anyone actually use this", "is TVL real", "how much revenue does this protocol make", "are these active users real", or "fees vs token incentives".
license: MIT
---

# Crypto Usage Metrics Check: Real Users, Fees, Revenue and TVL

Dashboards make every protocol look busy. Total value locked climbs when rewards are high and leaves when they stop. Active address counts jump when people farm an expected airdrop. This skill picks the metrics that fit the kind of project, pulls them from more than one source over a long enough window, and asks one hard question: how much of this activity would remain if nobody were paid to do it?

## Fit the metric to the project

Ask what the project is, then choose the two or three metrics that show real use for that kind of thing:

| Kind of project | Most telling metrics |
| --- | --- |
| Base network (layer 1 or 2) | Fees paid by users, active addresses, transactions excluding obvious spam, developer activity |
| Exchange (DEX) | Volume, fees to liquidity providers, unique traders, volume per unit of liquidity |
| Lending | Amounts actually borrowed, interest paid by borrowers, bad debt |
| Staking or restaking | Value staked, number of distinct stakers, share held by the largest few |
| Consumer app or game | Daily and monthly active users, retention after 30 days, spending by users |
| Bridge | Value moved, distinct users, value held in bridge contracts |

## Definitions to pin down

Write down how each source defines its numbers, because they differ:

- **Fees.** Total paid by users of the protocol.
- **Revenue.** The part of fees kept by the protocol or its token holders, after what is paid to liquidity providers, validators or others. Data sites use these words differently; quote the definition next to the number.
- **TVL.** Value of assets deposited, at current prices. It moves with prices even when nobody deposits or withdraws. It can count the same asset twice when a receipt token from one protocol is deposited in another, and some dashboards include the protocol's own token.
- **Active address.** An address that sent at least one transaction in the period. One person can control many addresses; one exchange address serves many people.

## Paid activity versus real use

The central comparison is what users pay against what the protocol pays them.

```text
incentive_spend_per_year = tokens emitted as rewards per year x token price
fees_per_year            = fees paid by users per year
subsidy_ratio            = incentive_spend_per_year / fees_per_year
```

Hypothetical example, for method only. A protocol emits rewards worth 10,000,000 a year at today's price, and users pay 2,000,000 a year in fees. The subsidy ratio is 5: for each unit of fees, the protocol pays five units of its own token to keep activity going. That can be a deliberate growth phase, but the user should know which phase it is in and how long the rewards last.

Other signs of paid or fake activity:

- Usage rose with a rewards or points programme and fell when it ended.
- Many new addresses doing the minimum actions in similar amounts, typical of airdrop farming.
- Volume far above what the liquidity could support, or traders who buy and sell to themselves (see [trading-volume-check](../trading-volume-check/SKILL.md)).
- TVL concentrated in a few depositors, often including the team or partners.

## Time window and trend

- Look at at least several months, and longer for mature projects. A single day or week says almost nothing.
- Show the trend in the unit that removes price effects where possible: TVL in units of the deposited asset as well as in money, active users, number of transactions.
- Compare with two or three direct competitors over the same window, using the same source and definition.

## Sources

Use the project's own analytics only as a starting point. Prefer independent dashboards and, where you can, check one or two numbers directly on chain, such as the fee balance of a contract or the transaction count over a day. Record the source and date for every figure. If two sources disagree by a lot, report both and explain the likely cause, usually a definition difference.

## Report

Give a short table of the chosen metrics with source, date and window, the subsidy ratio with the arithmetic, the trend in a sentence each, the comparison with peers, and a plain conclusion: mostly organic, mixed, or mostly paid for. Say what you could not measure. These are measures of use, not of what the token should be worth.
