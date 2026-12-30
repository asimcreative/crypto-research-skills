---
name: tokenomics-review
description: Reviews a token's supply and distribution, including max, total and circulating supply, market cap against fully diluted value (FDV), allocation to team and investors, emissions, burns and what creates demand, and checks the stated numbers against the chain. Use when someone asks "is the tokenomics good", "what is FDV", "market cap vs FDV", "why is market cap so low compared to FDV", "how inflationary is this token", or "who owns most of the supply".
license: MIT
---

# Tokenomics Review: Supply, Market Cap vs FDV, Allocation and Inflation

Tokenomics is the plan for how many tokens exist, who gets them, when they reach the market and what, if anything, makes people want to hold them. A strong product can still be a poor token if most of the supply sits with insiders who can sell soon. This skill builds a clean supply picture from primary sources, works out the numbers that matter, and names the pressure points. It explains. It never says whether the price is cheap.

## Collect the sources

- The project's own token documentation: allocation table, vesting terms, emission schedule. Record the date of the page.
- The token contract on a block explorer: total supply, decimals, and whether minting is possible (see [token-contract-check](../token-contract-check/SKILL.md)).
- Two or more market data sites for circulating supply and price. They often disagree, because each one decides for itself which wallets count as circulating. Write down which source gave which number.
- Any investor or sale announcements: round sizes, prices per token, lockups.

If the project publishes no allocation table at all, stop and report that. Everything below depends on it.

## The core numbers

```text
market_cap        = circulating_supply x price
fdv               = max_supply x price        (some sites use total_supply; say which)
float_percent     = circulating_supply / max_supply
insider_percent   = (team + investors + advisors) / max_supply
supply_growth_12m = tokens added to circulation in next 12 months / circulating_supply now
```

If there is no max supply (uncapped tokens), FDV has no fixed meaning. Use the issuance rate instead and say so.

## A worked example

Hypothetical numbers, only to show the method. Max supply 1,000,000,000. Circulating 150,000,000. Price 0.40.

- Market cap = 150,000,000 x 0.40 = 60,000,000.
- FDV = 1,000,000,000 x 0.40 = 400,000,000.
- Float = 15%. The other 85% has not reached the market yet.
- Say team plus investors hold 40% of max supply, all locked today, and 120,000,000 tokens unlock over the next 12 months. Circulating supply growth over 12 months = 120,000,000 / 150,000,000 = 80%.

The plain reading: for the price to stay flat while circulating supply grows 80% in a year, buyers must absorb all of those new tokens. That is not a prediction. It is the arithmetic the user should understand before anything else.

## Allocation table check

Rebuild the table yourself and make it add up to 100%. Common gaps:

- Buckets that add up to more or less than 100%.
- Vague buckets such as "ecosystem", "foundation", "reserve" or "marketing" with no rules for spending. These are often controlled by the team in practice. Ask who holds the keys and what the release rules are.
- Investor rounds where the price per token was far below today's price. Compute the multiple: current price / round price. A large multiple means early holders can sell at a profit even after a big fall.
- A "community" bucket that is mostly future liquidity mining. That is issuance used to pay for activity, not tokens given away to users.

## Emissions and sinks

- **Issuance.** Staking rewards, mining or validator rewards, liquidity incentives. Find the rate and whether it falls over time.
- **Sinks.** Fee burns, buybacks, tokens locked for access. Find out whether the sink is automatic in the contract, a team promise, or a governance vote that can change.
- **Net rate.** Issuance minus sinks, per year, as a share of circulating supply. A token marketed as deflationary should show a negative net rate on chain, not just in a diagram.
- **Staking is not a sink.** Staked tokens are still owned and can usually be unstaked after a waiting period. Data sites usually count them as circulating, and so should you.

## What creates demand

List every reason someone would need or want to hold the token, and rate each as real today, planned, or speculative:

- Required to pay fees on the network or in the product.
- Required as collateral or stake to do useful work.
- A share of fees or revenue paid to holders (check if this is live and how it is paid).
- Governance votes over a treasury or protocol settings.
- None of the above, which is common.

Where the only reason to hold is that others might pay more later, say so in plain words.

## Things that trip people up

- Comparing market caps of tokens with very different floats. Compare FDV as well, and the unlock schedule.
- Trusting one data site's circulating number. Check it against the explorer and the vesting schedule.
- Forgetting that a mint function, or a governance vote, can change max supply.
- Treating the token sale price as a floor. There is no floor.
- Reading "locked" as "never sold". Locks end. See [vesting-unlock-calendar](../vesting-unlock-calendar/SKILL.md).

## Report

Give: the source table with dates, the core numbers with the arithmetic shown, the allocation table rebuilt, the net issuance rate, the demand list with ratings, and the three biggest supply risks in plain words. Note every number you could not confirm on chain. Close by reminding the user this is a description of supply, not a view on price, and that they make their own decision.
