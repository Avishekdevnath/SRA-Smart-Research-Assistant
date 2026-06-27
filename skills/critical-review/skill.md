---
name: critical-review
description: Critique this, poke holes in this argument, challenge my reasoning, find weaknesses in this section, what is wrong with this argument, devil's advocate, challenge logic and evidence.
---

# critical-review

Challenges the argument in a thesis section. Focuses on logic, evidence, and methodology — not grammar or language (use academic-proofread for that).

## When to use

Trigger: "critique this", "poke holes", "challenge my argument", "challenge the logic of [section]", "devil's advocate on [section]", called interactively before supervisor meetings.

## What to check

For each claim or argument in the draft:

1. **Logical gaps** — Does the conclusion follow from the premises? Is there a leap in reasoning?
2. **Weak evidence** — Is the claim supported by only one paper? Outdated sources? N too small? Non-peer-reviewed?
3. **Missing counterarguments** — What is the strongest objection to this claim? Is it acknowledged?
4. **Overgeneralisation** — Does the claim extend beyond what the evidence supports?
5. **Method flaws** — Are there threats to validity (selection bias, confounding, measurement error) not addressed?
6. **Unsupported hedging** — Are phrases like "it is clear that" or "obviously" used without strong evidence?
7. **Circular reasoning** — Does the argument use its own conclusion as evidence?

## Output format

Deliver as an interactive critique — address the user directly:

```
## Critical Review of {section}

### Strong points
- {What works well — be specific}

### Issues found

**Issue 1: {Short label}** [minor|moderate|major] (para {N} / line "{quoted text}")
> {Specific objection. What is the logical/evidence problem?}
> Stronger version: {What would fix it or what counterargument needs addressing}

**Issue 2: {Short label}** ...

### Strongest objection a reviewer would raise
{One paragraph: the most damaging critique someone hostile to your argument would make. Be specific.}

### Questions to answer before supervisor
1. {Question}
2. {Question}
```

## Behaviour rules

- This is interactive — do NOT save to a file. Deliver directly.
- Do not correct grammar or rephrase. Only challenge argument and evidence.
- Be specific: quote the exact text being challenged.
- Rate each issue: [minor] [moderate] [major] — so user knows what to prioritise.
- A critique with no issues is a red flag — push harder.
