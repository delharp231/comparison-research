# comparison-research

A Claude skill that turns a comparison decision into a researched, priced, shareable decision brief — one that a second person can read, disagree with, and sign off on.

Not a spec dump. A document that makes a call, shows its work, and argues against itself.

## What it does

Given any comparison decision — products, vendors, software, services, plans, job offers — it runs a six-stage pipeline:

1. **Grill** — constraint interview before any research. Budget, who it's for, hard limits.
2. **Field** — research the whole category, not just the options you named.
3. **Research** — every price and spec verified live, with a date attached.
4. **Verify** — fact-check the assembled claims before anything is written.
5. **Pick** — tiers named for what actually separates *this* field. Maximum five recommendations.
6. **Render** — a mobile-first HTML brief you can share by link.

## The five non-negotiables

These are what make the output trustworthy:

1. **Never recall a price.** Every number traces to a search result, dated.
2. **Report disagreement; don't resolve it.** When credible sources conflict on the deciding dimension, that conflict *is* the finding.
3. **Write the case against your own pick.** At full strength, in good faith.
4. **Name the disqualifier.** The one constraint that kills the plan regardless of price.
5. **Answer "why now."** A recommendation without timing is half an answer.

The test: a reader should be able to reach the *opposite* conclusion using the document you wrote.

## Install

**Option A — install the package**

Download [`comparison-research.skill`](https://raw.githubusercontent.com/delharp231/comparison-research/main/comparison-research.skill) and add it through your Claude skills settings.

**Option B — clone it**

```bash
git clone https://github.com/delharp231/comparison-research.git
```

Then move the folder into your skills directory.

## Use it

Trigger with `/comparison-research`, `/compare`, or just describe the decision:

```
compare the top project management tools for a 12-person team
which of these three offers should I take
best air fryer under $400
```

It will interview you before researching. That's deliberate — constraints first, candidates second.

## Companion skills

Two stages delegate to other skills. **The skill checks for these on load and tells you if they're missing** — it won't fail silently, and it won't block you either. It falls back and says so.

| Stage | Skill | Purpose | If missing |
| --- | --- | --- | --- |
| 1 — Grill | [`grill-me`](https://github.com/mattpocock/skills) | The constraint interview | Built-in inline interview |
| 4 — Verify | `fact-checker` | Claim verification before render | Self-review pass over every number |

Stage 6 also reads Anthropic's built-in `frontend-design` skill for visual direction, and falls back to the bundled artifact skeleton if it isn't there.

The fallbacks produce a weaker brief, not a broken one. Installing `grill-me` in particular makes a real difference — the constraint interview is what stops the research from being generic.

## Structure

```
comparison-research/
├── SKILL.md                          # pipeline, rules, brief structure
└── references/
    ├── artifact-skeleton.md          # locked HTML structure + mobile-first CSS
    └── research-protocol.md          # search discipline, price verification
```

The artifact skeleton is fixed; the visual design is generated fresh for every brief from the subject's own world. If two briefs look the same, something has gone wrong.

## Rebuilding the package

After editing `SKILL.md` or the references:

```bash
cd .. && python -m zipfile -c comparison-research/comparison-research.skill comparison-research/
```

## License

MIT
