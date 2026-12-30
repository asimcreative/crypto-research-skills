---
name: block-explorer-reading
description: Explains how to read a block explorer page for a transaction, a wallet address or a token, so a beginner can confirm a payment, see where funds went, tell a contract from a wallet and avoid fake token transfers and poisoned addresses. Use when someone pastes a transaction hash or address and asks "did my transaction go through", "transaction pending for hours", "what does this transaction mean", "where did my tokens go", "how do I read Etherscan", or "trace this wallet".
license: MIT
---

# How to Read a Block Explorer: Transactions, Addresses and Tokens

A block explorer is a public website that shows what is recorded on a blockchain: every transaction, every address balance and every token contract. It is the first tool for almost every on-chain question, and it is read-only, so looking costs nothing and risks nothing. This skill explains what each part of the page means, in what order to read it, and the tricks that make beginners misread it. The agent explains what the page shows. It never asks for keys and never connects a wallet to the explorer.

## Pick the right explorer

- Each chain has its own explorer. An address can be valid on several chains that share a format, so a payment "missing" on one chain may be sitting on another. Ask which network the user selected when sending.
- Reach the explorer by typing its address or using a saved bookmark. Fake explorer sites exist and some push wallet connection or downloads.

## Reading a transaction on an account-based chain

For chains that work like accounts with balances (most smart-contract chains), read these fields in order:

1. **Status.** Success, failed, or pending. A failed transaction usually still paid a network fee, but the transfer did not happen.
2. **Block and confirmations.** How many blocks have been added since. Exchanges wait for a set number before crediting a deposit; the number is set by each exchange.
3. **From.** The address that signed and paid the fee.
4. **To.** For a plain coin transfer, this is the recipient. For a token transfer or any app action, this is usually the contract that was called, not the person who received tokens.
5. **Value.** The amount of the chain's native coin sent. Zero is normal for token transfers.
6. **Token transfers.** A separate section listing the tokens that actually moved, from whom, to whom. This is where the real recipient of a token transfer shows up.
7. **Method or function.** The action called, such as transfer, approve, swap. An "approve" moves nothing but grants spending rights (see [wallet-approval-review](../wallet-approval-review/SKILL.md)).
8. **Fee.** Gas used times the effective gas price, paid in the native coin. On many chains that price is a base fee plus a priority tip, and some layer 2 networks add a separate charge for posting data to the main chain, so the total can differ from a simple gas x price sum.
9. **Internal transactions and logs.** Movements made by contracts during the call. Check these when funds seem to vanish inside a swap or a bridge.

## Reading a transaction on a coin-output chain

Bitcoin and similar chains do not have balances on accounts. A transaction spends earlier outputs (inputs) and creates new ones (outputs).

- One output usually goes to the recipient. Another often goes back to the sender as change, to a new address the sender's wallet controls. Beginners often think the change output was sent to a stranger.
- The fee is the total of inputs minus the total of outputs. It is not shown as a separate transfer.

## Reading an address page

- **Wallet or contract.** A contract address has code; explorers show a contract tab. A wallet has none.
- **Balances.** Native coin and a token list. The token list can include spam tokens sent by strangers.
- **History.** Sort by oldest to see how the address was first funded. The first funder often says a lot about who controls it.
- **Name tags.** Labels such as an exchange name come from the explorer and the community. Useful, but not proof.

## Tricks that fool people

- **Fake tokens.** Anyone can create a token named after a famous stablecoin or coin. Check the contract address of a token in the transfer, not its name or logo.
- **Fake transfers in history.** Scammers make zero-value or tiny transfers so that a lookalike address appears in the user's history. Never copy an address from history without checking all of it.
- **Wrong network on a deposit.** If a user sent to an exchange on a network the exchange does not support for that coin, the transaction shows success on chain but the exchange may not credit it. Only the exchange's support, reached through its official site, can say whether it can recover it.
- **Spam tokens with a website in the name.** Visiting that site and connecting a wallet is how many drains start. Ignore them; do not try to sell or move them.
- **"Pending" for a long time.** Usually a fee set too low. On account-based chains every transaction from an address has a sequence number (nonce), so one stuck transaction blocks all later ones from that address. Wallets usually offer "speed up" (same nonce, higher fee) or "cancel" (a zero-value transaction to yourself with the same nonce and a higher fee). On Bitcoin-style chains the options are fee bumping where the wallet supports it, or waiting. Explain the options the user's wallet offers, and let the user act; the agent does not send anything.

## Tracing funds a few hops

To follow where money went, open the recipient address, look at its outgoing transfers just after it received the funds, and repeat. Write each hop as a line:

```text
hop | time | from | to | asset and amount | tx hash | label of the receiving address
```

Stop at an exchange deposit address, a mixer, a bridge, or after a handful of hops, and say where the trail ends. Do not claim to know who owns an address without evidence. For theft, this trail is what the user gives to the exchange and the police.

## Explain the result

Answer the user's actual question first, such as "yes, it arrived" or "it failed and the fee was spent", then show which fields prove it, with the explorer link. Keep jargon out or define it in the same sentence.
