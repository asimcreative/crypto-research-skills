---
name: wallet-approval-review
description: Helps a user list the token and NFT spending approvals their own wallet has granted, identify each spender, rank which ones are risky, and plan which to revoke, while the user signs every revoke themselves. Also explains signature requests such as permits before they are signed. Use when someone asks "how do I revoke token approvals", "what contracts can spend my tokens", "unlimited approval", "is this signature safe", "setApprovalForAll", "wallet drainer", or worries after visiting a suspicious site.
license: MIT
---

# Check and Revoke Token Approvals in Your Crypto Wallet

On smart-contract chains, using an app often means giving its contract permission to move a token from your wallet. That permission stays in place after you leave the app, often for an unlimited amount, until you remove it. Old approvals to contracts that are later hacked, and approvals tricked out of users by fake sites, are a common way wallets are emptied. This skill reviews the approvals on the user's own wallet, explains each one, and helps plan clean-up. The user does all signing. The agent never asks for a seed phrase or private key, never connects to the wallet and never sends a transaction.

## The kinds of permission

- **Token allowance.** A token contract records that a spender may move up to a set amount of the owner's tokens. Apps often ask for the largest possible amount, which wallets and tools show as "unlimited".
- **Approval for all.** For NFT collections, one approval can let an operator move every item in that collection, including ones bought later.
- **Signed permits.** Some tokens and some shared permit contracts accept an off-chain signature that creates an allowance. Signing it costs no fee and looks like a harmless message, but it grants spending rights. Anyone holding the signature can submit it until its deadline passes. A signature that has not been submitted yet does not show up in any approval list, so a clean list does not prove that a recent odd signature was harmless.
- **Shared approval contracts.** Some apps ask you to approve one shared permit contract once, then grant each app its own allowance inside it by signature. An approval checker may show only the one approval to the shared contract. Look for a view of the allowances held inside it, or revoke the approval to the shared contract itself if you no longer need it.
- **Delegates on other chains.** On Solana, a token account can have a delegate allowed to move a set amount. The same review idea applies.

## First, what happened?

Ask the user which situation they are in, because the advice differs:

1. **Routine clean-up.** No sign of trouble. Go through the list calmly.
2. **Signed something odd or visited a suspicious site.** Review now, and revoke anything granted to an unknown spender around that time. Drainers often act within minutes, so check the wallet's recent outgoing transfers on the explorer first. If an unsubmitted permit may exist, moving the affected tokens to a fresh wallet is the safer step, since revoking cannot cancel a signature nobody has used yet.
3. **Seed phrase or private key exposed.** Revoking is not enough, because the attacker can sign anything. The urgent step is to create a new wallet on a clean device and move remaining funds there, starting with the most valuable. Say this first.

## List the approvals

- Use the approval checker on the chain's block explorer, or a reputable approval-checking tool reached from a bookmark or a typed address. Only the public address is needed to view approvals. Viewing never needs a wallet connection.
- Record each row:

```text
token or collection | spender address | spender label | amount (or all) | date granted | tx hash
```

- Check every chain the user has used. Approvals are per chain.

## Judge each spender

- **Identify it.** Open the spender address on the explorer. Is it a verified contract with a recognised label for an app the user remembers using? Confirm the address against the app's own documentation where possible.
- **Unknown or unverified spender.** Highest priority to revoke, especially if granted around the time of a suspicious site visit.
- **Unlimited allowance on a valuable token.** Revoke or reduce if the app is no longer used.
- **Old apps.** Projects that have shut down or been hacked still hold their approvals. Revoke.
- **Approval for all on an NFT collection to an unfamiliar operator.** Revoke.

Present a ranked list: revoke now, revoke when convenient, keep (in active use and trusted).

## Revoking, done by the user

A revoke is an on-chain transaction from the user's wallet that sets the allowance to zero or turns off approval for all. It costs a network fee per revoke on most chains. Before the user signs:

- They should open the revoke tool from a trusted address, not a link someone sent.
- The wallet's confirmation screen should show an approve call with an amount of zero, or approval for all set to false, for the right token and spender. If the screen shows anything else, such as a transfer or a new approval, stop.
- If the wallet holds little of value, the fees may cost more than the risk. Let the user weigh that, and remind them that an approval also covers tokens of that kind that arrive in the wallet later.

Get the user's explicit go-ahead for the plan, then let them do each revoke. Confirm afterwards by refreshing the approval list.

## Before signing anything new

When the user shows a signature request, read it with them:

- Which site is asking, and was it reached from a trusted address?
- Is it a plain login message, or does it contain a spender, an amount, a deadline and a token, which are the parts of a permit?
- Does the wallet's simulation or warning show tokens leaving?

If it grants spending rights to an address the user cannot identify, advise them not to sign. Small habits help: approve only the amount needed, and keep most funds in a separate wallet that never connects to new apps.

## Wrap-up

Give the ranked approval list, the revoke plan the user approved, and any urgent step such as moving funds. Remind them that approvals are a recurring chore, not a one-time fix.
