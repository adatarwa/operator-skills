# Contributing to Operator Skills

This repo gets better with real operator input and real-world testing against Claude.

---

## What we need most

**Testing and triggering feedback.** Did a skill fail to trigger when it should have? Did it trigger on something irrelevant? Open an issue with the exact prompt you used and what happened.

**New skills.** Roles not yet covered: Engineering Management, Recruiting/Talent Acquisition, Data/Analytics, Executive Assistant, Investor Relations (dedicated). If you have deep operator experience in one of these, build the skill.

**Improving existing skills.** If a skill's output doesn't match how real practitioners in that role actually communicate, open a PR with the specific fix and why.

---

## How to add a new skill

1. Create `skills/[role-name]/SKILL.md` with correct YAML frontmatter:

```yaml
---
name: role-name-operator
description: [What it does] + [when to trigger, including casual phrasings] + [any critical guardrails]. Be "pushy" in the description — Claude under-triggers skills by default, so be explicit about when to use this even if the user doesn't use exact keywords.
---
```

2. Structure the body with:
   - Core principle (what makes this different from generic advice)
   - Critical boundaries (if the domain has legal/financial/safety considerations)
   - What this skill covers (numbered subsections matching real use cases)
   - Output format defaults
   - Pointer to `references/prompt-library.md`

3. Create `skills/[role-name]/references/prompt-library.md` with the full tested prompt patterns the skill is built from — these load only when Claude needs the detailed pattern, keeping the main SKILL.md lean.

4. Add the skill to the table in the main `README.md`.

---

## SKILL.md quality checklist

- [ ] Description triggers on casual phrasing, not just exact keyword matches
- [ ] Description is appropriately "pushy" about when to use it
- [ ] Body stays under 500 lines (move detail to references/)
- [ ] Any legal/financial/safety-sensitive domain explicitly states its boundaries
- [ ] Output format defaults are specific (word counts, structure), not vague
- [ ] Tested against at least 3 realistic prompts before submitting

---

## Testing your skill

Before submitting, test triggering with prompts that don't use the skill's exact name:

```
Good test: "this vendor keeps missing deadlines, what do I do"
  → should trigger operations-operator without saying "SOP" or "vendor management"

Bad test: "use the operations-operator skill to help me"
  → this tells you nothing about real-world triggering
```

If you have Claude Code access, you can use the `skill-creator` evaluation loop (see Anthropic's skill-creator skill) to benchmark triggering accuracy quantitatively.

---

## Pull request process

1. Fork the repo
2. Branch: `git checkout -b add-[skill-name]` or `fix-[skill-name]-[issue]`
3. Make changes following the structure above
4. Test triggering with at least 3 realistic prompts, paste results in the PR description
5. Submit — reviewed within 72 hours

---

## What we don't want

- Skills with vague, non-pushy descriptions that won't reliably trigger
- Generic advice with no specific output format or guardrails
- Skills duplicating an existing role without a genuinely different angle
- Removing the "requires professional review" boundaries from Legal, HR, or Finance skills

---

## Questions

Open a GitHub Issue with the `question` label.
