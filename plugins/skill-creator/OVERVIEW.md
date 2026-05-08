# skill-creator — at a glance

A skill for **building, improving, testing, and tuning other skills**. It runs an
interactive draft → test → review → revise loop with you, and bundles utilities
for benchmarking, blind A/B comparison, and tuning a skill's "trigger description"
so Claude reliably picks it up.

You don't need to know any jargon to use it. Just say what you want and Claude
will figure out where you are in the loop and pick up from there.

---

## What you can ask for

Each example shows a prompt you might type, what skill-creator will do, and why.

### "Help me make a skill that turns meeting notes into action items."
**Behavior:** Asks a few questions to nail down intent (when should it trigger,
what's the input, what's the output), drafts a `SKILL.md`, proposes 2–3 realistic
test prompts, runs them, and shows you the results to react to.
**Reason:** Skills are tiny prompts that get reused thousands of times — getting
the intent right up front prevents you from iterating on the wrong thing.

### "Here's a skill I already wrote — make it better."
**Behavior:** Skips the interview and jumps straight to the eval/iterate loop.
Snapshots your current version as the baseline, runs both old and new side by
side, and uses your feedback to drive each revision.
**Reason:** When a draft already exists, the value is in measuring change, not
re-deriving the goal.

### "Run my skill on these test cases and show me the results."
**Behavior:** Spawns parallel runs (with-skill and a baseline), captures timing
and tokens, grades outputs against assertions, and opens an HTML viewer with two
tabs: **Outputs** (click through each test case and leave inline feedback) and
**Benchmark** (pass rates, time, tokens, mean ± stddev, deltas).
**Reason:** Eyeballing one output is easy; spotting patterns across many runs is
where regressions and overfitting show up.

### "I think v2 is better than v1, but prove it."
**Behavior:** Runs the **blind comparator** — an independent agent gets both
outputs without knowing which is which and picks a winner against a rubric.
Then a post-hoc analyzer "unblinds" and explains *why* the winner won and what
the loser is missing.
**Reason:** Knowing which version produced an output biases the judgment. Blind
comparison gives you a cleaner signal when two versions look close.

### "Claude isn't picking up my skill when it should."
**Behavior:** Generates ~20 realistic trigger queries (mix of should-trigger and
near-miss should-not-trigger), lets you edit them in a browser, then runs the
**description optimization loop** — proposing improved descriptions, re-testing
each on a held-out split, and returning the best one. Updates the frontmatter
when done.
**Reason:** The description is the only thing Claude sees when deciding whether
to consult a skill. Fixing under-triggering often means rewording the
description, not the skill body.

### "Just vibe with me, I don't need a benchmark."
**Behavior:** Skips the formal eval scaffolding and works through the skill
qualitatively with you.
**Reason:** Subjective skills (writing voice, design taste) don't benchmark well
— human review is the right tool.

### "Package this up so I can install it."
**Behavior:** Runs `package_skill.py` and hands you a single `.skill` file.
**Reason:** Distribution is its own step; the loop above is about getting the
skill right first.

---

## Capabilities, briefly

| Capability | What it does |
|---|---|
| **Interactive authoring** | Captures intent, drafts `SKILL.md` (frontmatter + body), proposes test prompts |
| **Parallel test runs** | With-skill vs. baseline, in subagents, results saved per iteration |
| **Quantitative benchmark** | Pass rate, time, tokens — with mean ± stddev and deltas |
| **HTML eval viewer** | Click-through outputs + inline feedback + previous-iteration diffs |
| **Grader agent** | Checks each assertion with cited evidence; also flags weak assertions |
| **Blind comparator + analyzer** | Rigorous A/B between two versions, plus a "why" writeup |
| **Description optimizer** | Generates trigger queries, runs an optimization loop, picks the best description on a held-out split |
| **Packaging** | Bundles a finished skill into an installable `.skill` file |

---

## How it thinks about a skill

A skill is just a folder:

```
skill-name/
├── SKILL.md          (required: frontmatter + instructions)
├── scripts/          (executable helpers — run without loading into context)
├── references/       (docs loaded only when needed)
└── assets/           (templates, fonts, icons used in output)
```

Three loading levels (progressive disclosure):

1. **Metadata** (name + description) — always in context, ~100 words.
2. **`SKILL.md` body** — loaded when the skill triggers, aim for under 500 lines.
3. **Bundled resources** — pulled in only as needed.

The `description` is the **trigger** — write it to cover both *what the skill
does* and *when to use it*, and lean slightly pushy since Claude tends to
under-trigger skills.

---

## The loop, in one breath

> Decide what the skill should do → draft it → run a few realistic test prompts
> (with skill *and* baseline) → review outputs and benchmark side-by-side →
> revise → repeat until happy → optionally tune the description for triggering →
> package.

You can drop in or out of any step. Skill-creator will figure out where you are
and meet you there.
