---
name: audit-report-reading
description: Reads a smart contract security audit report and checks that it is genuine, that it covers the contracts actually deployed, what was found at each severity, and which findings were fixed or only acknowledged. Use when someone says "it's audited, so it's safe", asks "is this audit real", "how to read a smart contract audit", "what does this audit say", "are the critical issues fixed", or shares an audit PDF or an audit badge on a project site.
license: MIT
---

# How to Read a Smart Contract Audit Report

"Audited" is one of the most overused words in crypto marketing. An audit is a time-limited review, by one firm, of specific code at one moment. It can be excellent and still miss bugs, it can cover code that is not the code now running, and it can list serious problems the team chose not to fix. Some audit badges are simply fake. This skill checks whether the audit is real, what it covered, and what it really found.

## Is the audit real?

- Find the report on the audit firm's own website or its public report repository, not only on the project's site. Fake PDFs with real firm logos exist.
- If the firm has no public list of reports, look for an announcement from the firm's own official channel naming the project.
- Check the firm itself: a public team, a history of reports on known projects, and post-mortems where their audited code later failed. A firm nobody can trace adds little.
- Distinguish an audit from other badges. Identity checks of the team (often called KYC badges), automated scanner reports, and "listing reviews" are not code audits.

## What exactly was reviewed?

Every report has a scope section. Read it before the findings.

- **Which repository and commit.** Reports usually name a code repository and a commit hash, or list contract addresses. Write them down.
- **Which files.** Many reports cover only some contracts. A report on the token contract says nothing about the staking, bridge or vault contracts that hold user funds.
- **What was out of scope.** Off-chain parts, oracles, admin key handling and economic design are often excluded.
- **Dates.** The review period, and the date the fixes were reviewed. Compare with when the contracts were deployed.

## Does it match what is deployed?

This is where many "audited" claims fall apart.

- Compare the contract addresses in the report with the addresses in the project's official docs and on the explorer.
- If the report names a commit instead, compare the verified source on the explorer with the audited code at that commit. Even a quick check of contract names, function lists and key constants catches obvious mismatches. A full byte-level comparison needs a developer.
- If the contract is upgradeable (see [token-contract-check](../token-contract-check/SKILL.md)), check when it was last upgraded. Code deployed after the audit date was not covered by it.

## Read the findings

Reports sort issues by severity. Names differ between firms, but most use something like critical, high, medium, low and informational. Read the firm's own definitions in the report.

For each critical, high and medium finding, record:

```text
id | severity | short description | status (fixed / partly fixed / acknowledged / open) | verified by auditor?
```

- **Fixed and verified** means the auditor checked the fix. Better than "fixed" claimed by the team alone.
- **Acknowledged** means the team read it and chose not to change the code. Read their reason. It may be fine, or it may be the problem.
- **Centralisation findings** are common: an owner can mint, pause, upgrade or change fees. Teams often acknowledge these rather than fix them, which means the power still exists.

## Weigh it fairly

- More audits from different firms, a public bug bounty with real payouts, and a long time running with significant value without incident all add confidence. None of them prove safety.
- An audit with many critical findings fixed is not necessarily a bad sign; it may show the audit did its job. Many critical findings left open is.
- A very short report, generic findings that could apply to any contract, or no commit or address at all suggests a low-effort review.

## Summary for the user

Write it in plain words:

```text
Audit firm and where the report was confirmed
Scope: contracts covered / not covered
Matches deployed code: yes / no / could not confirm, with how you checked
Findings: counts by severity, and the open or acknowledged ones explained
Code changes since the audit: ...
Other assurance: other audits, bug bounty, time live
```

Close by stating that an audit lowers the chance of known kinds of bugs in the reviewed code, and cannot rule out loss.
