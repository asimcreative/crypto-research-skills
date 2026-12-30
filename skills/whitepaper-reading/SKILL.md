---
name: whitepaper-reading
description: Reads a crypto project's whitepaper or litepaper critically and turns it into a short list of claims, assumptions and open questions, so the reader knows what the paper proves and what it only promises. Use when someone shares a whitepaper PDF or link and asks "how to read a crypto whitepaper", "is this whitepaper legit", "summarize this whitepaper", "what does this token actually do", or "does this project even need a token".
license: MIT
---

# How to Read and Evaluate a Crypto Whitepaper

A whitepaper is written by the people who hope you will buy the token. Some are careful technical papers. Many are marketing with a few equations added. This skill reads one the way a sceptical engineer and a sceptical investor would read it together: it separates what is built from what is planned, finds the one or two assumptions everything rests on, and lists the questions the paper leaves open. The agent summarises and questions. It does not tell the user whether to buy.

## Before you read a page

- Get the exact document and its version or date. Projects often rewrite the paper after launch, so the version the user saw may differ from the current one. Note where it came from.
- Check the link sits on the project's own official domain, reached from a source the user trusts, and not on a lookalike domain or a file sent in a direct message.
- Ask what the user wants: a plain summary, a check before buying, or a comparison with another project. The depth changes with the goal.
- Ask whether the network or product is live. A live project can be checked against the chain and the code. A future one can only be checked for logic.

## Pass one: five questions

Read the abstract, the introduction and the conclusion first. Answer each question in one or two lines. If the paper cannot answer one, that gap is itself a finding.

1. What problem does it claim to solve, and for whom?
2. Why does this need a blockchain? What would break if one company ran an ordinary database instead?
3. Why does it need its own token, rather than an existing coin or a stablecoin?
4. How, if at all, does value reach token holders? Many tokens pay for nothing and receive nothing. Write "none stated" when that is the case.
5. What exists today, and what is future work?

## Pass two: the mechanism

Now read the technical sections. For each moving part (consensus, staking, rewards, burns, bonding curves, bridges, oracles), note three things:

- **Who must be trusted.** A company, a validator set, an oracle, a multisig, a bridge operator. Name it.
- **What happens under stress.** Price falls hard, many validators go offline, the oracle reports a wrong price, a large holder sells everything. Does the paper say?
- **Where rewards come from.** Rewards paid from new token issuance are dilution paid by every holder. Rewards paid from real fees by real users are a different thing. The paper should say which.

Treat adjectives as claims to test. "Deflationary" means nothing until you know both the issuance rate and the burn rate. "Secure" means nothing without a threat model. "Decentralised" means nothing until you count who can change the rules or upgrade the contracts.

## Warning signs in the text

- **Copied passages.** Pick three distinctive sentences and search them in quotes. Whole sections lifted from another project's paper point to a rushed or fake project.
- **Numbers with no source.** Market size, user counts, partner counts. Ask where each one came from.
- **Partners the partner never named.** Check the partner's own site or channels for the announcement.
- **Fixed or very high yields.** Yield has to be paid by someone. If the paper cannot say who, flag it.
- **Jargon that never becomes a process.** Rewrite the section as three plain steps. If that cannot be done, the section probably says nothing.
- **A roadmap of quarters with no checkable deliverables.**
- **No section on risks, limits or attacks.** Serious technical papers discuss failure.
- **A disclaimer that contradicts the pitch.** For example, the body hints at returns while the legal section says the token gives no rights to anything. The legal section is the part that binds.

## Test the paper against public evidence

For a live project, mark every major claim as confirmed, contradicted, or cannot check.

- **Code.** Is there a public repository? Does it implement what the paper describes? Look at commit history, the number of real contributors, and whether the repository is a fork of another project with the name changed.
- **Chain.** Does the token contract match the supply and features described? Use [token-contract-check](../token-contract-check/SKILL.md) and [tokenomics-review](../tokenomics-review/SKILL.md).
- **Product.** Does it work, and do people use it without being paid to? Use [usage-metrics-check](../usage-metrics-check/SKILL.md).

## The note you hand back

```text
Project / document version and date / source link
One-sentence summary in plain words
Needs a blockchain?    yes / doubtful / no, with the reason
Needs its own token?   yes / doubtful / no, with the reason
Value to holders:      fee share / governance only / none stated
Built today:           ...
Promised later:        ...
Key assumptions:       1. ...  2. ...
Claims checked:        confirmed / contradicted / cannot check, listed
Warning signs found:   ...
Questions for the team: ...
```

Keep the summary in the user's language level. Quote the paper's own words when a claim is surprising, with the page or section number, so the user can find it.

End by saying plainly that a good paper is needed but is far from enough, and that the note is research, not a recommendation. Do not give a buy or avoid verdict.
