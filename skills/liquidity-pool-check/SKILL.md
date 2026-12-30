---
name: liquidity-pool-check
description: "Checks the decentralised exchange pools where a token trades: how deep they are, what a sell of a given size does to the price, who holds the LP tokens or positions, and whether a liquidity lock is real and when it ends. Use when someone asks \"is liquidity locked\", \"how to check if liquidity is locked\", \"can the dev pull liquidity\", \"how much slippage if I sell\", \"is this a rug pull risk\", \"LP burned\", or \"how deep is the pool\"."
license: MIT
---

# Liquidity Pool Check: Is Liquidity Locked and How Much Slippage

For most new tokens the only place to sell is a decentralised exchange pool. If that pool is shallow, a modest sale crashes the price. If the person who supplied the liquidity can withdraw it, they can empty the pool and leave holders with tokens nobody can buy. That is the classic rug pull. This skill finds every pool, measures depth, estimates price impact for the user's own trade size, and checks who controls the liquidity and for how long.

## What to ask the user

- The token's contract address and chain (confirmed as in [token-contract-check](../token-contract-check/SKILL.md)).
- The size of the trade they have in mind, in their own currency. Price impact depends on size, so a general answer is less useful.

## Find the pools

- Use the token's explorer page and a DEX data site to list all pools: the paired asset (a major coin, a stablecoin, or another small token), the DEX, the pool type and its fee tier.
- A pool paired with another small or related token is weaker than one paired with a major coin or a stablecoin, because both sides can fall together.
- Note the total value in each pool in the user's currency, and compare the total across pools with the token's market cap. Thin liquidity against a large market cap means the quoted price cannot be realised by many holders at once.

## Estimate the price impact

For a classic constant-product pool (both reserves multiply to a constant):

```text
amount_after_fee  = amount_in x (1 - fee)
amount_out        = reserve_out x amount_after_fee / (reserve_in + amount_after_fee)
new_reserve_in    = reserve_in + amount_in        (the fee stays in the pool)
new_reserve_out   = reserve_out - amount_out
new_price         = new reserve_quote / new reserve_token
```

Hypothetical example, for method only. A pool holds 1,000,000 tokens and 50,000 stablecoins, so the spot price is 0.05. Say the pool fee is 0.3% (fee tiers differ by DEX and pool; read the real one). The user sells 50,000 tokens, worth 2,500 at spot.

- After fee: 49,850 tokens go in.
- Out: 50,000 x 49,850 / 1,049,850 = about 2,374 stablecoins, roughly 5% less than spot value.
- Reserves after: 1,050,000 tokens (the full 50,000 goes in, fee included) and 50,000 - 2,374 = 47,626 stablecoins.
- Price after: 47,626 / 1,050,000 = about 0.0454, about 9% below where it started. The next seller starts from that lower price.
- Tokens with a sell tax lose that cut before the swap, so the user receives less again. Add the tax found in [token-contract-check](../token-contract-check/SKILL.md).

Many pools today use concentrated liquidity, where providers choose price ranges. Depth then depends on how much liquidity sits near the current price, and it can thin out quickly as price moves. For those pools, use the DEX's own quote for the user's size, or read the depth chart, rather than the formula above. Always say the estimate excludes other traders acting at the same time.

## Who controls the liquidity

In classic pools, liquidity providers receive LP tokens that can be redeemed for their share of the pool. In concentrated pools, each position is usually an NFT. Find out where these sit:

- **Burned.** LP tokens sent to a burn address cannot be redeemed. That liquidity is permanent, though the token's own contract risks remain.
- **Locked in a locker contract.** Verify on chain, not from a screenshot or a badge on a website. Record the locker contract, the amount, the share of the pool it covers, the unlock date, and whether the lock owner can withdraw early or extend. A lock that ends next week protects little.
- **In a wallet.** If the deployer or a team wallet holds the LP tokens or position NFT, they can remove liquidity at any moment.
- **Partly each.** Add up the shares. "Liquidity locked" often means only part of it is.

Also check the pool's recent history: large liquidity removals, or liquidity added only minutes before a promotion push.

## Traps

- Trusting a "locked" badge without opening the lock contract.
- Checking one pool when most trading happens in another.
- Forgetting that a mint function or a sell tax in the token contract can wreck holders even when liquidity is locked forever.
- Assuming the pool value stays still. If the token's price halves, the stablecoin side of the pool shrinks and depth drops with it.
- Reading total value in the pool as money available to sellers. Only the paired-asset side pays sellers, and less of it with each sale.
- Setting a very high slippage tolerance so a sell "goes through". It invites front-running bots to take the difference, and on a taxed token it can hide how much is being lost.

## Present the result

```text
Pools: DEX / pair / type / fee / value (date and time)
Liquidity vs market cap: ...
Price impact for the user's size: estimate with the arithmetic, or the DEX quote
LP control: burned % / locked % until (date, contract) / in wallets %
Recent liquidity changes: ...
Concerns: ...
```

The agent does not place the trade or approve any token for a DEX. If the user decides to trade, they enter it themselves and should check the quoted output and slippage setting on the screen before signing.
