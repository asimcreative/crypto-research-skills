---
name: holder-concentration-check
description: Works out how concentrated a token's ownership really is by labelling the top holder addresses (exchanges, pools, vesting, burn, treasury, bridges), removing the ones that are not real holders, and finding linked wallets one person may control. Use when someone asks "who holds this token", "are the top holders whales", "is the supply concentrated", "how much does the dev hold", "top 10 holders percentage", "bundled wallets", or worries about a dump.
license: MIT
---

# Token Holder Concentration Check: Who Really Holds the Supply

The holders tab on a block explorer looks simple and is easy to misread. The biggest address is often an exchange holding coins for thousands of customers, a liquidity pool, or a burn address that nobody controls. Meanwhile one insider may hold a large stake split across many fresh wallets that each look small. This skill labels the top holders, removes the addresses that are not real owners, groups wallets that move together, and gives a concentration figure the user can trust.

## Pull the list

- Open the token's holders tab on the explorer for the right chain and contract (confirm the address first, see [token-contract-check](../token-contract-check/SKILL.md)).
- Take the top 50 holders, or top 100 for a widely held token. Record address, balance and share of supply, and the date and time you pulled it.
- Note which supply figure the share uses: total supply or circulating. Explorers usually use total supply.

## Label every address

Go down the list and give each address a label with the evidence for it. Explorer name tags help, but check them; tags can be wrong or missing.

| Label | How to recognise it | Count as a holder? |
| --- | --- | --- |
| Burn | Zero address or a well-known dead address; no one holds the key | No; remove it from supply too |
| Liquidity pool | A DEX pair or pool contract | No, but note who controls its liquidity |
| Exchange | Explorer tag, or many small deposits in and large moves out | Usually no; it is many customers |
| Vesting or lock contract | Verified contract with beneficiary and schedule | Count the beneficiary, on the unlock dates |
| Treasury or foundation | Named in docs, often a multisig | Yes, as team-controlled |
| Staking contract | Contract holding tokens deposited by many users | No; it is pooled user funds |
| Bridge | Contract locking tokens for another chain | No; but bridged supply exists elsewhere |
| Ordinary wallet | No code at the address | Yes |

When you are not sure, say "unlabelled" instead of guessing.

## Recompute concentration

```text
real_supply      = total_supply - burned
counted_holders  = top holders after removing pools, exchanges, staking, bridges, burn
top10_share      = sum of the 10 largest counted holders / real_supply
insider_share    = team + treasury + investor wallets and their vesting contracts / real_supply
```

Hypothetical example, for method only. Total supply 100,000,000. The top address holds 20% and is a burn address, so real supply is 80,000,000. The next is an exchange at 12%, then a pool at 8%. After removing those, the ten largest counted holders hold 24,000,000 tokens, so top-10 share is 24,000,000 / 80,000,000 = 30%. The raw explorer list would have suggested a much higher figure, driven by addresses nobody can sell from.

There is no fixed "safe" level. What matters is who the large holders are, whether their tokens are locked, and how their stakes compare with the liquidity available to sell into (see [liquidity-pool-check](../liquidity-pool-check/SKILL.md)).

## Look for linked wallets

One person can hold a large share through many addresses. Signs that wallets are linked:

- Funded with gas from the same source address, close together in time.
- Bought in the same block or the first few blocks after liquidity was added. Early buyers in the opening blocks are often bots or the launch team.
- Received tokens directly from the deployer or the team wallet, then never traded.
- Send tokens to the same exchange deposit address.
- Similar balances, created on the same day, with no other history.

Explorer funding traces and wallet-clustering tools can help; say which you used and how sure the link is. Linked wallets should be added together and reported as one group, with the evidence, using careful words such as "these addresses appear to be controlled together".

## Holder count is a weak signal

A rising number of holders looks healthy but can be manufactured. Airdropping tiny amounts to thousands of addresses raises the count without any real buyers. Check the median holding and how many holders have a balance worth more than a trivial amount at today's price.

## Report back

Give the date, the labelled top list, the raw and the adjusted top-10 share, the insider share with lock status, any linked wallet groups with evidence and confidence, and a plain summary of who could move the price by selling. Holdings change every block, so state that this is a snapshot. Do not call any wallet owner a scammer; describe what the chain shows.
