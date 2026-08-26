---
name: comparison-research
description: Turn a comparison decision into a researched, priced, shareable decision brief that a second person can act on. Use this whenever the user is weighing options against each other and wants help choosing — products, vendors, software, services, plans, tools, approaches, or job offers. Trigger on /comparison-research, /compare, "compare X and Y", "which should I buy", "help me pick between", "what's the best X for", "make a comparison table", "research these options", or any request that names two or more candidates and asks which one wins. Also trigger when the user names only a category ("best air fryer") — the field is the comparison. Runs a constraint interview first, researches live prices, verifies claims, and renders a mobile-first HTML decision memo with a stated recommendation and the honest case against it. Do NOT use for a single-option question with nothing to compare against, for step-by-step instructions (use how-to), or for editing existing prose (use six-rules or stop-slop).
license: MIT
metadata:
  trigger: Choosing between options where the decision needs research and someone else has to sign off
---

# Comparison Research

Take a comparison decision, do the research properly, and hand back a brief a second person can read and disagree with. Not a spec dump — a document that makes a call, shows its work, and argues against itself.

The output always assumes a **second reader**: a spouse, a manager, a co-founder, a client. Someone who wasn't in the research and has to sign off. That shapes everything below.

## Preflight: check dependencies

Before stage one, check the available skills list for `grill-me` and `fact-checker`.

If either is missing, flag it **once**, before doing anything else, then continue with the fallback. Never block the work on a missing dependency, and never raise it again in the same session.

Use this format, listing only what's actually absent:

```
⚠ Missing companion skills

This skill delegates two stages:
  • grill-me — the constraint interview → falling back to a built-in interview
  • fact-checker — claim verification → falling back to a self-review pass

Install grill-me: https://github.com/mattpocock/skills
Proceeding without them. The brief will be less rigorous.
```

**Fallbacks, when a dependency is absent:**

| Missing | Fall back to |
| --- | --- |
| `grill-me` | Run the constraint interview inline using the stage-one rules below. Same discipline: constraints before candidates, three questions per round maximum. |
| `fact-checker` | Self-review pass before render — re-read every number in the draft and confirm each traces to a search result from this session. Cut anything that doesn't. |
| `frontend-design` | Work from `references/artifact-skeleton.md` alone and derive palette and type from the subject's own world. |

The fallbacks produce a weaker brief, not a broken one. Say so plainly in the flag rather than pretending parity.

## The pipeline

Six stages, in order. Run the preflight check first, then don't skip stage one.

1. **Grill** — constraints before candidates. Invoke the `grill-me` skill.
2. **Field** — build the candidate set wide, then narrow it silently.
3. **Research** — every claim priced, dated, and sourced.
4. **Verify** — run the `fact-checker` skill over the assembled claims.
5. **Pick** — name the tiers that fit this field. Maximum five recommendations.
6. **Render** — mobile-first HTML artifact, fixed skeleton, fresh signature.

## The five non-negotiables

These are what make the brief trustworthy. Everything else is style.

1. **Never recall a price or a spec. Search it.** Every number in the brief comes from a search result in this session, with a date attached. If a number can't be verified, it doesn't appear — say the price varies rather than inventing a figure.
2. **Report disagreement; don't resolve it.** When sources conflict on the thing that matters, that conflict *is* the finding. Two labs splitting on cooking quality is more useful to the reader than a confident average. Say who found what and let the reader weigh it.
3. **Write the case against your own pick.** Every brief contains a section arguing for the option you didn't choose, made in good faith and at full strength. If you can't make that argument well, you haven't researched enough to make a recommendation.
4. **Name the disqualifier.** Find the one constraint that kills the plan regardless of price or preference — clearance, contract minimums, a platform dependency, a licence term. Give it its own section and its own visual. This is usually the single most valuable thing in the document.
5. **Answer "why now."** Is this the right moment to commit? Price history, product cycle, contract timing, a version about to ship. A recommendation without timing is half an answer.

## Stage detail

### 1. Grill

Run `grill-me` before researching anything. Constraints first: budget ceiling, who or what it's for, hard limits, the thing that would make an option an automatic no.

On mobile, or when the user has already given a detailed brief, compress the grilling into tappable option sets rather than one-question-per-turn prose. Three questions per round, as many rounds as the decision needs. Never more than three at once.

Stop grilling when you could defend a recommendation to a skeptic. Not before.

### 2. Field

Research wide — the whole category, not just the names the user mentioned. Users almost always name two brands when six are relevant. Pull in the obvious omissions.

Then narrow. **Publish only what you recommend, and never more than five.** The reader wants a decision, not an inventory. Add one line naming what you considered and cut, so the narrowing is visible without being a second document.

### 3. Research

See `references/research-protocol.md` for search discipline, price verification, and how to handle thin or conflicting evidence.

### 4. Verify

Run `fact-checker` over the assembled claims before rendering. Prices, specs, warranty terms, and any "as of" date. Fix what it flags. If something can't be verified, cut it rather than hedging it.

### 5. Pick

**Tiers are named per field, not fixed.** Look at what actually separates these options and name the axes accordingly:

- Price gap is the story → *Best overall* / *Best value*
- Use cases genuinely diverge → *Best for X* / *Best for Y*
- One option dominates → say so plainly and give one pick with a runner-up

Two or three tiers is typical. Five is the ceiling, not the target. If two "tiers" would recommend the same option, you have one tier.

Where the best and the best-value pick differ, say so directly and say what the premium buys — and what it does not buy.

### 6. Render

Always an HTML artifact. Read `references/artifact-skeleton.md` for the fixed structure and the mobile-first CSS architecture, then read the `frontend-design` skill for the fresh visual direction.

**Fixed:** section order, mobile-first breakpoint architecture, the head-to-head grid, tap-target sizes, the sticky jump nav, the sources footer.

**Fresh every time:** palette, typefaces, and the signature visual — derived from the subject's own world, never carried over from the last brief.

## The signature visual

Every brief gets one memorable graphic, and its job is fixed even though its form isn't: **it encodes the disqualifier.**

- Physical product → a dimensioned drawing of the clearance or footprint the buyer must measure
- Subscription or service → cost-over-time curve showing where the cheaper option overtakes
- Software or tooling → dependency or lock-in map
- Job offer → vesting or comp-over-time chart

Build it in inline SVG so it scales on a phone. One graphic, executed well. Not a dashboard.

## Brief structure

| Section | Job |
| --- | --- |
| Masthead | What's being decided, plus the constraints as stated |
| The picks | Recommendation cards, two to five, price forward |
| Head to head | The dimensions that actually differ, side by side |
| The case against | Full-strength argument for the option not chosen |
| The disqualifier | The constraint that kills it, plus the signature visual |
| Why now | Timing, price history, what's coming |
| Questions for you | Two to four specific questions for the second reader |
| Footer | Sources, dates, and a re-check warning |

End on questions, never on a summary. The reader's job is to answer, not to admire.

## Judgment notes

- **A brief that only argues one way is a sales page.** The reader should be able to reach the opposite conclusion using your own document. That's the test.
- **Contradict yourself when the research says to.** If stage-three research undercuts something you said earlier in the conversation, lead with that. Correcting yourself in public is the strongest trust signal the document has.
- **Constraints stated by the user are quoted, not paraphrased.** Their budget is their budget. Don't round it or reinterpret it.
- **The second reader has no context.** No callbacks to the conversation, no "as we discussed." The document stands alone.
- **Don't pad the field to look thorough.** Five weak options is worse than two strong ones.
- **Prices rot.** Every brief carries a visible check date and a line telling the reader to re-verify before committing.

## Pairs with

- `grill-me` — the constraint interview at stage one (delegated to; falls back if absent)
- `fact-checker` — claim verification at stage four (delegated to; falls back if absent)
- `frontend-design` — the fresh visual direction at stage six
- `six-rules` — run over the brief's prose if it reads thick
- `handoff` — when the decision spans sessions

The first three are checked at preflight. The last two are optional and never flagged.

## License

MIT
