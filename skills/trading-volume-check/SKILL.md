---
name: trading-volume-check
description: Checks where a token trades and whether its reported trading volume is real, using order book depth, bid-ask spread, volume against market cap, trade patterns and exchange quality, and estimates the cost of a trade of the user's size. Use when someone asks "is this volume fake", "how to spot wash trading", "where can I sell this token", "why is volume so high for a small coin", "order book depth", or "is this exchange legit".
license: MIT
---

# Fake Trading Volume Check: Wash Trading, Order Book Depth and Spread

Volume is quoted everywhere as proof that a token is popular and easy to trade. Reported volume can be inflated by exchanges chasing rankings, by market makers trading with themselves, and by bots on decentralised exchanges. What a holder needs to know is simpler: if I need to sell my size, where can I do it, and at what cost? This skill answers that with depth and spread, and treats headline volume as a claim to test.

## Questions to ask

- Which token, by contract address and chain, so the right markets are found.
- The size the user might trade, in their own currency.
- Which exchanges the user can actually use. Access depends on the country they live in and each exchange's licensing there; the user should check the exchange's own terms and their regulator, and the agent should not assume.

## Map the markets

From a market data site, list the markets where the token trades: exchange, pair, reported 24-hour volume, and share of total volume. Then note:

- How much of the reported volume sits on one or two venues.
- Whether those venues are well known, with public company details, licensing where they operate, and a record of letting users withdraw. A token whose volume is mostly on obscure venues is harder to exit than the headline suggests.
- Decentralised exchange pools separately (see [liquidity-pool-check](../liquidity-pool-check/SKILL.md)).

## Depth and spread

These are harder to fake than volume, because they are orders resting in the book that others can trade against.

```text
mid_price   = (best_bid + best_ask) / 2
spread_pct  = (best_ask - best_bid) / mid_price x 100
depth_2pct  = value of buy orders within 2% below mid   (and sell orders within 2% above)
```

Many data sites show depth within 2% of the price for each market. Use the exchange's own order book to confirm for the market that matters.

Hypothetical example, for method only. Best bid 0.995, best ask 1.005, so mid is 1.000 and the spread is 0.010 / 1.000 = 1%. Buy orders within 2% below mid are worth 8,000 in total. Reported 24-hour volume is 5,000,000, which is 625 times that depth. A seller of 20,000 worth would eat through the whole 2% band, more than twice over, and push price lower still. Depth this thin next to that much volume does not fit together; something in the volume figure is likely not organic.

## Signs the volume is not real

None of these proves wash trading alone. Several together are strong evidence.

- Volume very large compared with market cap and with depth, as in the example above.
- Volume flat across all hours of the day, with no rise and fall around active trading hours.
- Many trades of the same size, or round sizes, at regular intervals.
- Large volume with almost no price movement, day after day.
- Volume on one obscure exchange far above volume on better-known ones for the same token.
- On decentralised exchanges, a small number of addresses making most of the trades, often buying and selling back and forth.

Some data sites publish adjusted or "trusted" volume figures that try to remove suspect venues. Note which method you used and where the figure came from.

## Cost of the user's trade

For each market the user can use:

- Spread cost: about half the spread on entry and half on exit for a market order at small size.
- Walk the order book: add up orders on the side the user would hit until their size is filled, and find the average fill price. Compare with mid.
- Add the exchange's trading fee from its own fee page.

Report the total as a percent of the trade value. If the user's size would move the price by more than a small amount, say so and suggest they consider the cost before deciding, rather than suggesting a trade.

## Exchange checks

If the user would hold funds on an exchange to trade:

- Does it publish proof-of-reserves or audited accounts, and what do they cover? Proof of reserves often shows assets without showing all liabilities.
- Are there recent reports of withdrawal delays?
- Is it licensed or registered where the user lives? Check the regulator's official register, not the exchange's claim.

## What to hand back

Markets table with venues and shares, spread and 2% depth for the main markets, the list of wash-trading signs found, the estimated cost for the user's size with arithmetic, and exchange notes. The agent does not open accounts, move funds or place orders.
