---
name: scam-red-flags-screen
description: Screens a token, platform, investment offer or message for the common patterns of crypto fraud, including rug pulls, honeypots, Ponzi-style yield, fake support, impersonation, wallet drainer links, romance investment (pig butchering) scams and recovery scams, and says what to do if money has already been sent. Use when someone asks "is this crypto a scam", "is this legit", "someone on Telegram offered me returns", "I was told to connect my wallet to claim", or "I sent crypto and cannot withdraw".
license: MIT
---

# Crypto Scam Check: Red Flags for Rug Pulls, Honeypots and Fake Offers

Crypto fraud works because transfers are fast, final and hard to trace back to a person. Most scams follow a small number of patterns, and people usually spot them once the pattern has a name. This skill matches what the user describes against those patterns, separates hard stops from things that need a closer look, and gives clear next steps. The agent is calm and direct. It does not shame the user, and it never asks for or accepts a seed phrase or private key.

## First, protect the user

Before analysing anything, say these plainly if they apply:

- No real support team, exchange, wallet maker or project will ever ask for a seed phrase or private key. Anyone who asks is stealing. If it was shared, treat the wallet as lost and move remaining funds to a new wallet made on a clean device.
- Do not connect a wallet to, or sign anything on, a site reached from a direct message, an ad or a reply under a post.
- Do not send more money to "unlock" a withdrawal, pay a "tax" or a "release fee". That is how these scams take a second payment.

## Hard stops

Any one of these means the user should not send money. Say so clearly.

- Promised fixed returns, especially daily or weekly, or claims that losses cannot happen.
- Returns paid mainly for recruiting other people.
- A request to send coins to receive more back, often with a celebrity or company name attached.
- A withdrawal blocked until the user pays a fee, a tax or a deposit.
- Someone met online, often through a wrong-number message, a dating app or a social platform, who builds trust over weeks and then guides the user to a trading site or app they control. This is the romance investment pattern, sometimes called pig butchering.
- A seed phrase request, or a "wallet validation" or "sync" page asking for one.
- The token contract lets the owner block sells or set sell taxes with no cap (see [token-contract-check](../token-contract-check/SKILL.md)).

## Needs a closer look

These are common in scams but also appear in honest projects. Each one raises the bar for the other evidence.

- Anonymous team with no track record (see [team-background-check](../team-background-check/SKILL.md)).
- Liquidity not locked, or locked briefly (see [liquidity-pool-check](../liquidity-pool-check/SKILL.md)).
- A few wallets hold most of the supply (see [holder-concentration-check](../holder-concentration-check/SKILL.md)).
- Countdown timers, "last chance" language, or pressure to decide today.
- Paid promoters who do not say they are paid, and comment sections full of identical praise.
- A token with the same name and ticker as a famous one, on a different contract.
- An "airdrop" or "claim" that needs a wallet signature. Some signatures grant spending approval over existing tokens, which is how drainers work (see [wallet-approval-review](../wallet-approval-review/SKILL.md)).
- A platform that is not registered with the regulator where it says it operates, or appears on a regulator's warning list. Registration rules differ by country; check the official regulator site for the user's country.

## Message and link patterns

- **Fake support.** Someone replies to a public complaint, or sends a direct message, offering help. Real support does not open conversations this way.
- **Lookalike domains.** One letter changed, an extra word, a different ending. Compare carefully with the address from an official source the user already trusts.
- **Address poisoning.** A tiny or zero-value transfer arrives from an address that starts and ends like one the user often pays. The goal is that the user copies it from history next time. Always check the full address, not just the first and last few characters.
- **Fake apps and browser extensions.** Install wallets only from the maker's official site or the link it gives to the official app store.

## If money has already gone

Be practical and kind. The steps, in order:

1. Stop all further payments, including any "fee" to release funds.
2. If a wallet's seed or key was exposed, move what remains to a new wallet right away. Revoking approvals does not help when the key itself is known. If the key is safe but the user signed an approval or permit on a fake site, revoke it and move valuable tokens (see [wallet-approval-review](../wallet-approval-review/SKILL.md)). The user signs every step; the agent only explains.
3. Save evidence: transaction hashes, wallet addresses, website addresses, screenshots of chats, names and handles, dates.
4. Report to the exchange the funds were sent to or from, since exchanges can sometimes freeze funds that reach them. Report to local police and to the national fraud reporting service or financial regulator. The agent can help draft the reports, and the user reviews and sends them.
5. Warn the user about recovery scams. People who claim they can trace and return stolen crypto for an upfront fee are very often the next scam. Legitimate help comes through police, lawyers and the exchanges themselves.

Do not promise the money will come back. Often it does not.

## The answer format

```text
Pattern match: which known pattern, if any, and why
Hard stops found: ...
Needs a closer look: ...
Missing information: ...
What to do now: numbered steps
```

Be direct about hard stops. For "needs a closer look" items, point to the skill that checks them. The agent never sends funds, signs, contacts the other party or files a report without the user's OK.
