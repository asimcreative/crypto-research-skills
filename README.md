# Crypto Research Skills: 17 agent skills for researching a crypto token or project before you put money in

**Crypto Research Skills is a free, open-source collection of 17 agent skills for checking a crypto token or project: reading the whitepaper, testing the tokenomics and unlocks, checking the team, reading the contract and liquidity on chain, and spotting scams. Each skill is a SKILL.md file that tells an AI agent what to find out first, what to check on chain, which traps to avoid and how to report what it found. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/crypto-research-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/crypto-research-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/crypto-research-skills/)**

> **Note:** These skills are for education and research. They are not financial or legal advice, they make no buy or sell calls, and no amount of research removes the risk of losing money. Crypto assets can lose all their value.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/crypto-research-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/crypto-research-skills --skill scam-red-flags-screen
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/crypto-research-skills
/plugin install crypto-research-skills@crypto-research-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [audit-report-reading](skills/audit-report-reading/SKILL.md) | Reads a smart contract security audit report and checks that it is genuine, that it covers the contracts actually deployed, what was found at each severity, and which findings were fixed or only acknowledged. |
| [block-explorer-reading](skills/block-explorer-reading/SKILL.md) | Teaches how to read a block explorer page for a transaction, a wallet address or a token, so a beginner can confirm a payment, see where funds went, tell a contract from a wallet and avoid fake token transfers and poisoned addresses. |
| [community-signal-check](skills/community-signal-check/SKILL.md) | Assesses a crypto project's community channels and social presence for real engagement versus bought followers, bot activity, undisclosed paid promotion, handle changes and how moderators treat hard questions. |
| [governance-treasury-check](skills/governance-treasury-check/SKILL.md) | Finds out who can really change a crypto protocol and spend its treasury, by checking admin keys, multisig signers and thresholds, timelocks, emergency powers, token voting power, turnout and what the treasury holds. |
| [holder-concentration-check](skills/holder-concentration-check/SKILL.md) | Works out how concentrated a token's ownership really is by labelling the top holder addresses (exchanges, pools, vesting, burn, treasury, bridges), removing the ones that are not real holders, and looking for linked wallets that one person may control. |
| [liquidity-pool-check](skills/liquidity-pool-check/SKILL.md) | Checks the decentralised exchange pools where a token trades, including how deep they are, what a sell of a given size would do to the price, who holds the liquidity provider tokens or positions, and whether a liquidity lock is real and when it ends. |
| [scam-red-flags-screen](skills/scam-red-flags-screen/SKILL.md) | Screens a token, platform, investment offer or message for the common patterns of crypto fraud, including rug pulls, honeypots, Ponzi-style yield, fake support, impersonation, drainer links, romance investment scams and recovery scams, and says what to do if money has already been sent. |
| [stablecoin-backing-check](skills/stablecoin-backing-check/SKILL.md) | Checks what keeps a stablecoin at its peg, whether reserves held by an issuer, crypto collateral locked in contracts or an algorithm, and reviews reserve reports, redemption rights, freeze powers and price history for depegs. |
| [team-background-check](skills/team-background-check/SKILL.md) | Checks the people behind a crypto project using public professional records, past projects, code history and official registries, and separates verified facts from self-made claims, including how to weigh an anonymous team. |
| [token-contract-check](skills/token-contract-check/SKILL.md) | Reads a token's smart contract on a block explorer, read-only, to find who controls it and what they can do, such as mint new tokens, pause or block transfers, change sell taxes or upgrade the code, and confirms the contract address is the real one. |
| [token-research-report](skills/token-research-report/SKILL.md) | Pulls the findings of a token or project review into one dated, sourced research note with a plain summary, ranked risks, open questions and what would change the picture, without a buy or sell call. |
| [tokenomics-review](skills/tokenomics-review/SKILL.md) | Reviews a token's supply and distribution, including max, total and circulating supply, market cap against fully diluted value, allocation to team and investors, emissions, burns and what creates demand, and checks the stated numbers against the chain. |
| [trading-volume-check](skills/trading-volume-check/SKILL.md) | Checks where a token trades and whether its reported trading volume is real, using order book depth, bid-ask spread, volume against market cap, trade patterns and exchange quality, and estimates the cost of a trade of the user's size. |
| [usage-metrics-check](skills/usage-metrics-check/SKILL.md) | Checks whether a crypto protocol or network is really used by looking at fees, revenue, active addresses, transactions, total value locked and retention, and separates organic use from activity paid for by token incentives, airdrop farming or double counting. |
| [vesting-unlock-calendar](skills/vesting-unlock-calendar/SKILL.md) | Builds a month-by-month calendar of when locked team, investor and treasury tokens unlock, sizes each unlock against circulating supply and trading volume, and checks the stated schedule against vesting contracts on chain. |
| [wallet-approval-review](skills/wallet-approval-review/SKILL.md) | Helps a user list the token and NFT spending approvals their own wallet has granted, identify each spender, rank which ones are risky, and plan which to revoke, while the user signs every revoke themselves. |
| [whitepaper-reading](skills/whitepaper-reading/SKILL.md) | Reads a crypto project's whitepaper or litepaper critically and turns it into a short list of claims, assumptions and open questions, so the reader knows what the paper proves and what it only promises. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Someone sent me a new token and says it will go up. Is it a scam? | [scam-red-flags-screen](skills/scam-red-flags-screen/SKILL.md) |
| Can the developer mint more tokens or stop me from selling? | [token-contract-check](skills/token-contract-check/SKILL.md) |
| The site says liquidity is locked. How do I know that is true? | [liquidity-pool-check](skills/liquidity-pool-check/SKILL.md) |
| Market cap looks small but FDV is huge. What does that mean for me? | [tokenomics-review](skills/tokenomics-review/SKILL.md) |
| I connected my wallet to a strange site. What can it still do? | [wallet-approval-review](skills/wallet-approval-review/SKILL.md) |
| Turn everything I found into one note I can share with friends. | [token-research-report](skills/token-research-report/SKILL.md) |

## Who it is for

For anyone who is about to buy a token, join a project or hold a stablecoin and wants to know what they are getting into: beginners who have never opened a block explorer, and experienced holders who want a repeatable checklist. You get step-by-step research methods for whitepapers, supply and unlocks, contract permissions, liquidity locks, holder concentration, audits, governance, real usage and common scam patterns, plus a template for a dated, sourced research note. The skills explain and check. They never tell you what to buy, and they never connect a wallet or sign anything for you.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the scam-red-flags-screen skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is the difference between market cap and fully diluted value?

Market cap is the circulating supply times the price. Fully diluted value is the maximum supply times the price, so it includes tokens that are still locked or not yet issued. A big gap between the two means a lot of supply has yet to reach the market.

### Does renounced ownership mean a token contract is safe?

No. Renouncing removes only the powers guarded by the owner check. Other roles, a proxy admin that can upgrade the code, or hard-coded special addresses can still exist, so the contract and its admin settings need to be read in full.

### Is a locked liquidity pool proof that a token cannot be rugged?

No. A lock protects only the share of liquidity it covers and only until its end date, and it should be checked on chain rather than trusted from a badge. The token contract can still allow minting, blocked sells or high sell taxes.

### Does an audit mean a crypto project is safe?

An audit is one firm's review of specific code at one moment. Check that it is listed on the auditor's own site, that it covers the contracts actually deployed, and which findings were left open. It lowers some risks and removes none.

### How can I tell if a crypto token's trading volume is fake?

Compare reported volume with order book depth and spread. Very high volume next to thin depth, flat volume around the clock, repeated trade sizes and volume concentrated on obscure exchanges are common signs of wash trading.

### Can these skills tell me which crypto to buy?

No. They help you research and understand risk, and they leave the decision to you. For decisions that matter to your finances, talk to a licensed adviser where you live.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/crypto-research-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
