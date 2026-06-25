# Product Management Prompt Library — Reference

## PRD

```
Feature: [name]
Product context: [what product does, who uses it]
Problem: [specific customer pain]
Who experiences it: [user type/persona]
Evidence: [user research, tickets, data]
What we're building: [describe]
Out of scope: [exclusions]
Success metrics: [how we know it worked]
Edge cases: [tricky scenarios]

Format: problem statement, proposed solution (user stories),
functional requirements (numbered), non-functional requirements,
out of scope, success metrics, open questions.
```

## User stories

```
Feature: [name]
User type: [who] | Goal: [what they're trying to do]
Current friction: [what's hard today]

Write 5-8 stories: "As a [user], I want [action] so that [outcome]"
Per story: acceptance criteria (specific/testable), edge cases,
priority (must/should/nice-to-have).
```

## Synthesize customer interviews

```
[X] interviews. Notes: [paste]

Give: top 3 most frequent pain points, exact customer language
used (for copywriting), jobs-to-be-done, insights that surprised
or contradicted assumptions, most-requested feature/change,
which hypothesis this confirms or kills.
```

## Analyze product reviews

```
[paste reviews from App Store/G2/Capterra/etc.]

Give: top 5 things customers love (their language), top 5
complaints (specific), most-requested missing features, which
personas seem most satisfied vs frustrated, competitors mentioned
and what's said about them.
```

## Prioritization framework

```
Backlog items: [paste list]
Current strategy/focus: [what matters this quarter]
Constraints: [team size, tech debt, dependencies]

Apply [RICE/ICE/MoSCoW] scoring per item with score + reasoning.
Flag dependencies. Give top 5 recommendations with reasoning.
```

## Quarterly roadmap narrative

```
Audience: [all-hands/investors/leadership/customers]
Building: [major initiatives]
Why: [strategic reasoning]
NOT building (and why): [trade-offs made]
Success at end of quarter: [outcomes]

Write narrative (not feature list) explaining the "why" and
trade-offs. Under 400 words.
```

## Product update for leadership

```
Period: [quarter/month]
Shipped: [list with impact]
Key metrics: [product KPIs and movement]
What we learned: [user insights]
Next: [roadmap priorities]
Decisions needed: [if any]

Under 400 words. Lead with impact/outcomes, not features.
```

## Explain technical trade-off to non-technical stakeholders

```
Technical situation: [accurate description]
Options considered: [list]
Key point to convey: [the takeaway]
Need from them: [decision/alignment/info]

No jargon. Use an analogy if it helps — be honest about the
trade-off, don't oversimplify or hide a real risk.
```

## Release notes

```
Changes: [list]
Why each matters to users: [context]
Breaking changes: [if any]
Audience: [developers/end users/enterprise]
Tone: [brand voice]

Changelog style, headers for major vs minor. Lead with most
impactful change.
```

## Feature announcement (3 formats)

```
Feature: [what it does]
Helps: [user type] | Solves: [specific pain]
Access: [where to find it] | Caveats: [if any]

Write THREE: in-app notification (under 50 words), email
(under 200 words), blog post (400-600 words, tells the
"why we built this" story).
```
