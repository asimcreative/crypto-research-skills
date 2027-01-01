# Crypto Research Skills: 17 agent skills for crypto research and token due diligence: checking a coin's contract, liquidity, holders, tokenomics and scam risk before you buy

**Crypto Research Skills is a free, open-source collection of 17 agent skills for crypto research and token due diligence: checking whether a token is a scam or a honeypot, reading its contract, liquidity lock and top holders on chain, testing tokenomics, FDV and unlocks, and vetting the whitepaper, audit and team. Each skill is a SKILL.md file that tells an AI agent what to find out first, what to check on chain, which traps to avoid and how to report what it found. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/crypto-research-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/crypto-research-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/crypto-research-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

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
| [block-explorer-reading](skills/block-explorer-reading/SKILL.md) | Explains how to read a block explorer page for a transaction, a wallet address or a token, so a beginner can confirm a payment, see where funds went, tell a contract from a wallet and avoid fake token transfers and poisoned addresses. |
| [community-signal-check](skills/community-signal-check/SKILL.md) | Assesses a crypto project's Telegram, Discord and social accounts for real engagement versus bought followers, bot activity, undisclosed paid promotion, handle changes and how moderators treat hard questions. |
| [governance-treasury-check](skills/governance-treasury-check/SKILL.md) | Finds out who can really change a crypto protocol and spend its treasury, by checking admin keys, multisig signers and thresholds, timelocks, emergency powers, token voting power, turnout and what the treasury holds. |
| [holder-concentration-check](skills/holder-concentration-check/SKILL.md) | Works out how concentrated a token's ownership really is by labelling the top holder addresses (exchanges, pools, vesting, burn, treasury, bridges), removing the ones that are not real holders, and finding linked wallets one person may control. |
| [liquidity-pool-check](skills/liquidity-pool-check/SKILL.md) | Checks the decentralised exchange pools where a token trades: how deep they are, what a sell of a given size does to the price, who holds the LP tokens or positions, and whether a liquidity lock is real and when it ends. |
| [scam-red-flags-screen](skills/scam-red-flags-screen/SKILL.md) | Screens a token, platform, investment offer or message for the common patterns of crypto fraud, including rug pulls, honeypots, Ponzi-style yield, fake support, impersonation, wallet drainer links, romance investment (pig butchering) scams and recovery scams, and says what to do if money has already been sent. |
| [stablecoin-backing-check](skills/stablecoin-backing-check/SKILL.md) | Checks what keeps a stablecoin at its peg (reserves held by an issuer, crypto collateral locked in contracts, or an algorithm) and reviews reserve reports, redemption rights, freeze powers and price history for depegs. |
| [team-background-check](skills/team-background-check/SKILL.md) | Checks the people behind a crypto project using public professional records, past projects, code history and official company registries, and separates verified facts from self-made claims, including how to weigh an anonymous team. |
| [token-contract-check](skills/token-contract-check/SKILL.md) | Reads a token's smart contract on a block explorer, read-only, to find who controls it and what they can do, such as mint new tokens, pause or block transfers, change sell taxes or upgrade the code, and confirms the contract address is the real one. |
| [token-research-report](skills/token-research-report/SKILL.md) | Pulls the findings of a token or project review into one dated, sourced crypto research note with a plain summary, ranked risks, open questions and what would change the picture, without a buy or sell call. |
| [tokenomics-review](skills/tokenomics-review/SKILL.md) | Reviews a token's supply and distribution, including max, total and circulating supply, market cap against fully diluted value (FDV), allocation to team and investors, emissions, burns and what creates demand, and checks the stated numbers against the chain. |
| [trading-volume-check](skills/trading-volume-check/SKILL.md) | Checks where a token trades and whether its reported trading volume is real, using order book depth, bid-ask spread, volume against market cap, trade patterns and exchange quality, and estimates the cost of a trade of the user's size. |
| [usage-metrics-check](skills/usage-metrics-check/SKILL.md) | Checks whether a crypto protocol or network is really used by looking at fees, revenue, active addresses, transactions, total value locked (TVL) and retention, and separates organic use from activity paid for by token incentives, airdrop farming or double counting. |
| [vesting-unlock-calendar](skills/vesting-unlock-calendar/SKILL.md) | Builds a month-by-month calendar of when locked team, investor and treasury tokens unlock, sizes each unlock against circulating supply and trading volume, and checks the stated vesting schedule against vesting contracts on chain. |
| [wallet-approval-review](skills/wallet-approval-review/SKILL.md) | Helps a user list the token and NFT spending approvals their own wallet has granted, identify each spender, rank which ones are risky, and plan which to revoke, while the user signs every revoke themselves. |
| [whitepaper-reading](skills/whitepaper-reading/SKILL.md) | Reads a crypto project's whitepaper or litepaper critically and turns it into a short list of claims, assumptions and open questions, so the reader knows what the paper proves and what it only promises. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Someone sent me a new token and says it will go up. Is it a scam? | [scam-red-flags-screen](skills/scam-red-flags-screen/SKILL.md) |
| I bought a token but I can't sell it. Is it a honeypot? | [token-contract-check](skills/token-contract-check/SKILL.md) |
| The site says liquidity is locked. How do I check that is true? | [liquidity-pool-check](skills/liquidity-pool-check/SKILL.md) |
| Market cap looks small but FDV is huge. What does that mean for me? | [tokenomics-review](skills/tokenomics-review/SKILL.md) |
| I connected my wallet to a strange site. What can it still do, and how do I revoke it? | [wallet-approval-review](skills/wallet-approval-review/SKILL.md) |
| Turn everything I found into one research note I can share with friends. | [token-research-report](skills/token-research-report/SKILL.md) |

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

### How do I research a crypto token before buying?

Confirm the real contract address from official sources, then check what the contract owner can do, whether liquidity is locked, who holds the supply and when locked tokens unlock. After that, read the whitepaper, audit and team claims against what the chain and public records show. These skills walk an agent through each step and write it up as a dated, sourced note.

### How can I tell if a token is a honeypot?

A honeypot lets you buy but blocks or heavily taxes selling, usually through a blocklist, a pause switch, a sell tax with no cap or transfer rules that treat chosen wallets differently. Read the verified contract for those functions and who controls them, and treat scanner results as a second opinion. If the owner can still change fees or the blocklist, a clean result today can change tomorrow.

### What is the difference between market cap and fully diluted value?

Market cap is the circulating supply times the price. Fully diluted value is the maximum supply times the price, so it includes tokens that are still locked or not yet issued. A big gap between the two means a lot of supply has yet to reach the market.

### How do I check if a token's liquidity is locked?

Find who holds the pool's LP tokens or position NFT on the block explorer. If they sit in a locker contract, open that contract and read the amount, the share of the pool it covers and the unlock date; if they sit in a team wallet, the liquidity can be removed at any time. A lock badge on a website is not proof.

### Does an audit mean a crypto project is safe?

No. An audit is one firm's review of specific code at one moment. Check that it is listed on the auditor's own site, that it covers the contracts actually deployed, and which findings were left open; it lowers some risks and removes none.

### How do I revoke token approvals in my wallet?

Look up your public address in the block explorer's approval checker or a trusted approval tool, then revoke the spenders you do not recognise or no longer use. Each revoke is a transaction you sign yourself and usually costs a network fee. If your seed phrase was exposed, revoking is not enough: move your funds to a new wallet.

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
