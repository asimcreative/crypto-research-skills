---
name: token-contract-check
description: Reads a token's smart contract on a block explorer, read-only, to find who controls it and what they can do, such as mint new tokens, pause or block transfers, change sell taxes or upgrade the code, and confirms the contract address is the real one. Use when someone asks "is this token contract safe", "can the dev mint more", "is ownership renounced", "is this a honeypot", "why can't I sell my token", "check this token contract", or pastes a contract address.
license: MIT
---

# Token Contract Check: Mint, Pause, Blacklist, Tax and Honeypot Powers

A token is a program. Whoever controls that program may be able to print more tokens, stop holders from selling, take a cut of every sale, or replace the code entirely. This skill reads the contract and its admin settings on a public block explorer and writes down, in plain words, what powers exist and who holds them. Everything here is read-only. The agent never connects a wallet, never uses a "write" function, and never buys or sells to test.

## Step 1: confirm the address

Scams copy the name, ticker and logo of real tokens. Anyone can deploy a token called anything.

- Get the contract address from at least two independent official places: the project's own site or docs, and its official announcement channel. Then confirm a major market data site lists the same address for the same chain.
- Check the chain. The same project can have different addresses on different networks, and bridged versions are separate contracts.
- If the user found the address in a direct message, a reply under a post, or a search ad, treat it as unconfirmed until it matches the official sources.

## Step 2: basic facts on the explorer

Open the token's page on the chain's block explorer and record:

- Is the source code verified (published and matched to the deployed bytecode)? Unverified code means you cannot read what it does. That alone is a serious warning for a token asking for public money.
- Deployer address and deployment date. Look at what else the deployer created. A deployer that launched many short-lived tokens is a strong warning.
- Total supply and decimals, compared with the project's documents.
- Is it a proxy? Explorers often show "read as proxy" or name an implementation contract. A proxy means the logic can be replaced by whoever controls upgrades.

## Step 3: who holds power

Find every privileged role. Common patterns:

- An `owner()` function. If it returns the zero address, ownership was renounced for functions guarded by that check. That does not cover other roles or a proxy admin.
- Role-based access, often `hasRole` with named roles such as admin, minter or pauser. List who holds each role.
- A proxy admin or upgrade authority, stored separately from the token owner.
- Hard-coded addresses inside functions that get special treatment. Read the code for them; they do not show up in `owner()`.
- Ownership that can come back. Some contracts "renounce" through a lock function that stores the old owner and hands control back after a set time, or keep a second hidden admin variable. Read how renounce is done, not only its result.

For each holder of power, note whether it is a single wallet, a multisig (and its threshold, for example 3 of 5), a timelock (and its delay), or a governance contract. A single wallet with upgrade power can change everything at any moment.

## Step 4: dangerous functions

Search the verified source for these and read what each one does. Names vary; read the logic, not just the name.

| Look for | What it can let the controller do | Why it matters |
| --- | --- | --- |
| mint, issue | Create new tokens | Dilutes holders, can be dumped into the pool |
| pause, setTradingEnabled | Stop all transfers or trading | Holders cannot sell |
| blacklist, blocklist, setBot | Block chosen addresses | Can stop ordinary buyers from selling |
| excludeFromFee, excludeFromLimits | Let chosen wallets skip taxes and limits | Insiders can sell freely while everyone else pays or is blocked |
| setFee, setTax, setSellFee | Change the cut taken on buys or sells | A sell tax raised near 100% makes the token unsellable |
| maxTx, maxWallet, cooldown | Limit transfer sizes or timing | Can be tightened so sells fail |
| custom transfer hooks or overridden balance logic | Change balances outside normal transfers | A sign of deliberate tricks |
| upgradeTo, setImplementation | Swap the contract logic | Every check here can be undone |
| withdraw, rescue, sweep | Move tokens or coins held by the contract | Can drain funds held by the contract |

A limit with a fixed maximum in code (for example, a fee that can never exceed a stated small amount) is far less dangerous than one with no cap. Note the cap if there is one.

## Other chains

On chains with a different token model, the same questions have different names. For tokens on Solana, check the token's mint authority (can more be created) and freeze authority (can accounts be frozen), and whether it uses the newer token program with extensions such as transfer fees, a permanent delegate or a transfer hook. On other chains, ask the same questions: who can mint, who can freeze, who can change the rules.

## Automated scanners

Token security scanners and honeypot checkers exist and are quick. Use them as a second opinion, name which one you used, and confirm their flags in the source. They miss new tricks and can flag harmless code. A scanner result is a snapshot: if the owner can still change fees, limits or the blocklist, a "pass" today says nothing about tomorrow. Some people test with a tiny buy and sell. That spends the user's money, a honeypot can allow small sells or sells by chosen wallets and block everyone else later, and the agent must not do it.

## Write it up

```text
Chain / address / sources that confirm the address
Verified source: yes / no      Proxy: yes / no, admin = ...
Owner / roles: who, and what kind of account (wallet, multisig m-of-n, timelock delay)
Powers found: mint / pause / blacklist / fee change (cap) / limits / upgrade / withdraw
Code oddities: ...
Scanner used and its result, with which flags were confirmed in code
Unknowns: ...
```

Explain each power in one sentence a beginner can follow. Finish by saying that a clean contract only removes contract risk; it says nothing about the team, the liquidity or the price. Pair it with [liquidity-pool-check](../liquidity-pool-check/SKILL.md).
