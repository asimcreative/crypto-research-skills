---
name: governance-treasury-check
description: Finds out who can really change a crypto protocol and spend its treasury, by checking admin keys, multisig signers and thresholds, timelocks, emergency powers, token voting power, turnout and what the treasury holds. Use when someone asks "is this DAO really decentralised", "who controls the treasury", "what is the multisig threshold", "can governance be taken over", "how long is the timelock", or "how much runway does the treasury have".
license: MIT
---

# DAO Governance and Treasury Check: Who Controls the Protocol

Many projects describe themselves as run by their community, while a few people hold keys that can upgrade the contracts, move the treasury or pause everything. That is not always bad; early projects often need fast fixes. The user should know who holds which power, how fast they can use it, and what the treasury can pay for. This skill maps that from on-chain facts and the governance record.

## Map every lever

List the powers that exist and who holds each one. Start from [token-contract-check](../token-contract-check/SKILL.md) for the token, then repeat for the protocol's main contracts.

```text
power | contract | held by | type of holder | delay before it takes effect
```

Typical powers: upgrade contracts, change fees or interest settings, add or remove collateral, change oracle sources, mint tokens, pause, move treasury funds, change the rules of governance itself.

Types of holder, from fastest and most concentrated to slowest and widest:

1. A single wallet.
2. A multisig wallet that needs some number of signers out of a set.
3. A timelock in front of a multisig or vote, which forces a waiting period before changes run.
4. An on-chain token vote that executes automatically.

## Check the multisigs

For each multisig, read on chain, not from the docs:

- Threshold and number of signers, for example 3 of 5.
- Signer addresses. Are signers named publicly? Are any of them obviously the same person, such as several addresses funded from the same wallet?
- Whether signers are independent of the core team.
- Recent transactions: what was signed, how often, and whether it matched public announcements.

A low threshold, unnamed signers, or signers all from one company mean the community governance described elsewhere may not be where decisions are made.

## Timelocks and emergency powers

- Find the delay on the timelock contract itself. A delay gives users time to see a change coming and leave if they disagree. A very short delay gives little protection.
- Check which functions bypass the timelock. Emergency "guardian" roles that can pause or cancel are common. Pausing to stop a hack is reasonable; a guardian that can also move funds is a different matter.

## Token voting

If the project uses token votes:

- **Who holds the votes.** Use [holder-concentration-check](../holder-concentration-check/SKILL.md) on voting power, including delegated votes. If the team, investors and a few delegates together can pass any vote, say so.
- **Quorum and pass rules.** What share must vote, and what share must agree.
- **Turnout.** Look at recent proposals: share of supply that voted, and whether results were close or near-unanimous.
- **Binding or advisory.** Some votes happen off chain and a multisig then decides whether to carry them out. Check whether passed proposals were actually executed.
- **Takeover risk.** If voting power can be borrowed or bought cheaply compared with the treasury it controls, a hostile proposal could pass. Note whether the project has defences such as vote delays or snapshot timing.

## Treasury

- List the treasury addresses from the docs and confirm on chain.
- Break holdings down: the project's own token, stablecoins, major coins, other tokens.
- Treasury value held in the project's own token is not the same as money. Selling it pushes the price down, and its value falls when the token falls.
- Estimate runway if the project publishes spending: stable assets divided by monthly spending. If spending is not published, say so; that is itself a transparency gap.
- Check recent large outflows and whether each one matches an approved proposal or a public report.

## Hypothetical example

A protocol says it is community governed. On chain, the upgrade role belongs to a 2 of 4 multisig with no timelock, and all four signers were funded from one address. Votes happen off chain and are carried out by the same multisig. The treasury is mostly in its own token. Plain summary: two keys, possibly controlled by one group, can change anything immediately, and the treasury's spending power depends on the token price. That is a fact pattern for the user to weigh, not a verdict.

## Report

Give the power map, multisig details, timelock delays and bypasses, voting concentration and turnout, the treasury breakdown and runway, and a short "who can change what, and how fast" summary. List anything you could not confirm on chain.
