# 🧠 Operator Skills

**11 installable Claude Skills that turn your AI agent into an expert business operator.**

Drop these into Claude Code, Claude Cowork, or any Claude.ai project, and your AI stops giving generic advice and starts behaving like an experienced Sales lead, CFO, HR director, or General Counsel — with the specific judgment calls, output formats, and guardrails real operators actually use.

This is the companion project to [`ai-for-operators`](https://github.com/adatarwa/ai-for-operators), which is the human-readable prompt library. This repo packages that same expertise as **Agent Skills** — so instead of copy-pasting prompts, you install a skill once and Claude automatically applies the right behavior every time.

---

## What's a Skill?

A Claude Skill is a folder containing a `SKILL.md` file that teaches Claude how to handle a specific domain of work — when to apply specialized behavior, what output format to use, and what guardrails to respect. Skills load automatically when relevant to what you're asking, with no special syntax or commands needed.

Read more: [Anthropic's Skills documentation](https://docs.claude.com)

---

## The 11 skills

| Skill | What it does |
|-------|---------------|
| [`sales-operator`](skills/sales/SKILL.md) | Prospecting, discovery call prep, objection handling, proposals, pipeline review, forecasting |
| [`operations-operator`](skills/operations/SKILL.md) | SOPs, vendor communication, root cause analysis, process redesign, ops reporting |
| [`finance-operator`](skills/finance/SKILL.md) | Board/investor narrative, variance explanation, financial policy, contract financial review |
| [`hr-operator`](skills/hr/SKILL.md) | Job descriptions, interview kits, performance reviews, PIPs, offers, sensitive communication |
| [`procurement-operator`](skills/procurement/SKILL.md) | RFQs, supplier evaluation, contract review, negotiation prep, performance management |
| [`marketing-operator`](skills/marketing/SKILL.md) | Campaigns, content, competitor/audience research, positioning, case studies |
| [`customer-success-operator`](skills/customer-success/SKILL.md) | QBRs, churn risk assessment, onboarding plans, renewals, executive communication |
| [`legal-operator`](skills/legal/SKILL.md) | Contract review, legal research briefing, policy drafting, due diligence, legal memos |
| [`customer-support-operator`](skills/customer-support/SKILL.md) | Response drafting, knowledge base articles, ticket triage, incident communication |
| [`product-operator`](skills/product/SKILL.md) | PRDs, user research synthesis, roadmap prioritization, release notes |
| [`founder-operator`](skills/founder/SKILL.md) | Investor communication, decision stress-testing, hiring calls, customer discovery, positioning |

Every skill ships with a `references/prompt-library.md` containing the full set of tested prompt patterns it's built from — Claude consults these automatically when a request matches a specific scenario.

---

## What makes these different from a prompt list

Every skill encodes three things a plain prompt can't:

1. **Triggering logic** — the skill activates automatically on relevant requests, even casually phrased ones ("this customer seems quiet lately" triggers `customer-success-operator` without the user saying "churn risk").
2. **Domain guardrails** — `legal-operator` and `hr-operator` explicitly require flagging when something needs qualified professional review. `finance-operator` explicitly refuses to invent financial figures.
3. **Output discipline** — word limits, required structure (e.g. always show scoring reasoning, not just a ranking), and defaults that match how real operators actually communicate.

---

## Installation

### Claude Code / Claude Cowork

```bash
git clone https://github.com/adatarwa/operator-skills.git
```

Claude Code uses the **folder name** (not the `name:` field inside SKILL.md) as the skill identifier. Copy the skill folder(s) you want directly into `~/.claude/skills/`:

```bash
cp -r operator-skills/skills/sales ~/.claude/skills/sales-operator
cp -r operator-skills/skills/finance ~/.claude/skills/finance-operator
# ...or copy all 11 at once, renaming each to match its name: field:
for skill in sales operations finance hr procurement marketing customer-success legal customer-support product founder; do
  cp -r "operator-skills/skills/$skill" "~/.claude/skills/${skill}-operator"
done
```

Restart Claude Code (skills load at session startup). Verify installation by typing `/skills` — you should see all installed skills listed.

### Claude.ai (Projects)

1. Download the skill folder(s) you want from `skills/`
2. In your Claude.ai Project settings, upload the `SKILL.md` and `references/` folder as project knowledge
3. Claude will apply the skill's behavior within that project automatically

### Verify it worked

Type `/skills` in Claude Code to confirm the skill appears in your installed list.

Then test triggering with something casual — not the skill's exact name:

```
"This customer hasn't logged in for 3 weeks, should I be worried?"
```

If `customer-success-operator` is installed correctly, Claude responds with a structured risk assessment (risk level, likely cause, 14-day action) rather than generic advice.

---

## Using multiple skills together

Skills compose naturally. A founder working on a fundraise might have `founder-operator` and `finance-operator` both installed — Claude will draw on both when the request touches investor narrative *and* financial variance explanation in the same conversation.

---

## Repo structure

```
operator-skills/
├── skills/
│   ├── sales/
│   │   ├── SKILL.md
│   │   └── references/prompt-library.md
│   ├── operations/
│   │   ├── SKILL.md
│   │   └── references/prompt-library.md
│   ├── finance/
│   ├── hr/
│   ├── procurement/
│   ├── marketing/
│   ├── customer-success/
│   ├── legal/
│   ├── customer-support/
│   ├── product/
│   └── founder/
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## Related project

[`ai-for-operators`](https://github.com/adatarwa/ai-for-operators) — the human-readable version of this same expertise. Read it in a browser, copy a prompt, paste it manually into any AI tool. Use that repo if you're not running Claude Code/Cowork; use this repo if you are.

---

## Contributing

Found a gap in a skill's behavior? Want to add a 12th skill (e.g. engineering management, recruiting)? See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — use it, fork it, build on it.

---

*Built for operators who run their work through Claude.*
