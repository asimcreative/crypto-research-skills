---
name: stablecoin-backing-check
description: Checks what keeps a stablecoin at its peg (reserves held by an issuer, crypto collateral locked in contracts, or an algorithm) and reviews reserve reports, redemption rights, freeze powers and price history for depegs. Use when someone asks "is this stablecoin safe", "what backs this stablecoin", "attestation vs audit", "can I redeem it for dollars", "why did it depeg", or wants to compare stablecoins before holding one.
license: MIT
---

# Stablecoin Backing Check: Reserves, Redemption and Depeg Risk

A stablecoin is only as stable as the thing that lets holders swap it back for the reference currency. For some coins that is an issuer holding cash and government bills. For others it is crypto collateral locked in a contract and sold off when it falls. For others it is an incentive design that works until confidence breaks. This skill identifies which kind the coin is, then asks the questions that matter for that kind. It describes risk. It does not rank a coin as safe.

## Which kind is it?

Read the issuer's documentation and decide:

- **Reserve-backed by an issuer.** A company holds assets off chain and promises to redeem coins for the reference currency.
- **Crypto-collateralised.** Users lock crypto worth more than the coins they mint, and positions are liquidated if the collateral value falls too far.
- **Algorithmic or synthetic.** Stability comes from minting and burning a second token, from trading positions that offset each other, or from other mechanisms rather than full collateral.

Many coins mix these. Write down each part.

## Reserve-backed coins

- **Who is the issuer, and where is it regulated?** Find the legal entity, then look it up on the official register of the regulator it names. Stablecoin rules are being written and changed in many countries; tell the user to check the current rules where they live from the official regulator, and do not quote them from memory.
- **What is in the reserves?** Cash at banks, short-term government bills, repurchase agreements, money market funds, or riskier items such as commercial paper, loans or other crypto. Note the share of each, from the latest report.
- **What kind of report?** An attestation is an accountant's statement about reserves at a point in time, usually a single date. An audit is a fuller examination of financial statements over a period. They are different levels of assurance. Note which it is, which firm signed it, how often it is published and the date of the latest one.
- **Who can redeem, and how?** Often only verified customers above a minimum amount can redeem directly with the issuer, with fees and processing times. Everyone else relies on selling on the market. Read the terms.
- **Are reserves kept apart from the issuer's own assets?** The terms or the regulator's rules should say what happens to holders if the issuer fails.

## Crypto-collateralised coins

- **Collateral mix.** Which assets back the coin, and in what shares. If a large part is another stablecoin, this coin inherits that coin's risks.
- **Collateral ratio.** Total collateral value divided by coins outstanding, from the protocol's dashboard, checked on chain where you can.
- **Liquidation design.** At what ratio positions are liquidated, and whether liquidations kept working during past sharp price falls.
- **Oracles.** Where prices come from, and what happens if the oracle is wrong or late.
- **Governance.** Who can change collateral types and parameters (see [governance-treasury-check](../governance-treasury-check/SKILL.md)).

## Algorithmic and synthetic coins

Ask what happens when many holders want out at once. If the answer depends on people buying a second token, or on funding rates staying positive, then the peg depends on conditions that can reverse quickly. Several such designs have lost their peg completely in the past. Describe the mechanism step by step under heavy redemptions and let the user see the loop.

## Checks for every stablecoin

- **Contract powers.** Most issuer-backed coins can freeze addresses and some can seize or reissue. Find these in the contract (see [token-contract-check](../token-contract-check/SKILL.md)). This protects against theft and also means the issuer can block a holder.
- **Price history.** Look at the lowest prices reached on several venues over the coin's life, not just one exchange. Note each depeg, how deep, how long, and the cause the issuer gave.
- **Where it trades and how deep.** A coin with little market depth can trade below its peg even when reserves are fine (see [trading-volume-check](../trading-volume-check/SKILL.md)).
- **Yield.** If holding the coin pays interest, find out where that money comes from: interest on reserve assets, lending the coins out, trading strategies, or new token issuance. Each source carries its own risk, and a platform paying the yield adds its own failure risk on top of the coin's. In some countries paying yield on a stablecoin is restricted; check the official rules where the user lives.
- **Wrapped and bridged copies.** A copy on another chain is backed by the bridge as well as the issuer.

## Write-up

```text
Coin / issuer / type
Backing: composition and source report (type, firm, date)
Redemption: who, minimum, fee, time
Contract powers: freeze / seize / pause / upgrade
Peg history: depegs with depth, length, cause
Depth: main markets
Extra risks: bridge, collateral dependence, yield source
Unknowns: ...
```

End by reminding the user that "stable" describes a goal, not a promise that the coin cannot lose value, that rules differ by country, and that for large holdings they should read the issuer's terms in full.
