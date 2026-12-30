---
name: team-background-check
description: Checks the people behind a crypto project using public professional records, past projects, code history and official company registries, and separates verified facts from self-made claims, including how to weigh an anonymous team. Use when someone asks "who is behind this token", "is the team doxxed", "are these founders real", "check the team on this crypto project", "fake team photos", or "the advisors look fake".
license: MIT
---

# Crypto Project Team Background Check

When a project fails or disappears, the question that matters is who was responsible and whether they can be found. This skill builds a short, sourced profile of each key person from public professional information, checks the claims the project makes about them, and states clearly how much of the team is verified. It is research into public roles, not into private lives. The agent does not contact anyone without the user's explicit OK.

## Limits that come first

- Use only public, professional information: work history, public talks, published code, company filings, court and regulator records that are public.
- Do not dig into home addresses, family members, private accounts or anything a person has not made public about their work. Do not publish or pass on personal data found by accident.
- Do not message, call or email any team member, investor or advisor unless the user asks you to and approves the exact message first.
- Report facts with sources. Write "I could not find any record of X" rather than "X is a fraud".

## Make the list of claims

From the project's site, docs, pitch deck and announcements, list every person shown and what is claimed about them:

```text
name | role in project | claimed past roles | claimed education | links given | photo used
```

Add the company or foundation behind the project, its claimed country, and any named investors, advisors and partners. Each line is a claim to check, not a fact.

## Verify each person

Work through these in order. Stop going deeper on a person once the core claims are confirmed by independent sources.

1. **Identity is consistent.** Same name, face and history across the project site, professional profiles, talks and code accounts. Profiles created recently with few connections, no history before the project, or a sudden name change deserve a note.
2. **Photo is theirs.** Run a reverse image search on each headshot. Stock photos, photos of other people, and generated faces are common in fake teams. Generated faces often show odd ears, earrings, teeth, glasses or backgrounds.
3. **Past roles confirmed by the other side.** If someone claims a role at a known company or university, look for confirmation from that organisation or from colleagues, not just the person's own profile. A claim of "ex-engineer at a large tech firm" with nothing else is weak.
4. **Track record in crypto.** Search the name with past project names and with words such as "rug", "exit", "hack", "lawsuit" and "SEC" or your country's regulator. Read results critically: angry posts are not proof. Look for primary sources such as court filings, regulator notices and post-mortems.
5. **Code history.** For technical founders, look at their public repositories: long history, real commits to real projects, and commits to this project's code. An account that only forks repositories proves little.
6. **Public appearances.** Recorded conference talks, podcasts and interviews where the person speaks about the work are strong evidence that a real person holds the role.

## Check the entity and the backers

- **Company registry.** Look the legal entity up in the official registry of the country it claims. Note registration date, directors if listed, and status. Rules and what is public differ by country, so use the official registry, not a third-party summary, and say which one you used.
- **Regulator lists.** Many national financial regulators publish warning lists of unlicensed firms. Search the entity and its brand names on the regulator list for the user's country and the entity's country.
- **Sanctions.** If the user is a business or will deal with the entity directly, point them to their own country's official sanctions search. Do not judge sanctions matters yourself.
- **Investors and advisors.** Confirm each named fund or advisor on that fund's or person's own channels. Fake investor logos and advisors who never agreed to the role are a known pattern.

## How to weigh an anonymous team

Anonymous builders are common in this field and some have built lasting projects. Anonymity is not proof of a scam, but it moves all the weight onto other evidence.

- What can they lose? A long public pseudonymous record, reputation across many projects, or funds locked under their control for years all create accountability. A brand new handle creates none.
- "Verified by a launchpad" or "KYC done with an auditor" means one private company holds an ID document. It does not give buyers any way to hold anyone to account. Ask who holds the record and under what terms it would ever be released.
- With an anonymous team, the contract permissions, liquidity lock and treasury controls matter even more. Pair this check with [token-contract-check](../token-contract-check/SKILL.md) and [governance-treasury-check](../governance-treasury-check/SKILL.md).

## Output table

```text
person | claim | evidence found | source link | status (verified / partly / not found / contradicted)
```

Then a short summary: how many key people are verified, any contradictions, any past project problems backed by primary sources, the entity and registry result, and what remains unknown. Close by noting that a verified team lowers one kind of risk and removes none of the others.
