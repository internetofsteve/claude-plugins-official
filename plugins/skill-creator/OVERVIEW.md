# skill-creator — at a glance

A workbench for **building, improving, testing, and tuning Claude skills**. It
guides you through an interactive draft → test → review → revise loop, and
ships utilities for benchmarking variants of a skill against each other,
running blind A/B comparisons, and tuning the trigger description so Claude
actually picks the skill up.

You don't need to know any jargon to use it. Say what you want; skill-creator
figures out where you are in the loop and meets you there.

---

## What is a skill, really?

Not a one-liner prompt. A skill is a small software project that Claude can
consult on demand:

```
skill-name/
├── SKILL.md          frontmatter (name + trigger description) + instructions
├── scripts/          executable code Claude runs for deterministic work
├── references/       docs/specs/playbooks loaded only when relevant
└── assets/           templates, fonts, icons, fixtures used in output
```

Skills can be substantial: multi-step workflows, domain-organized references
(e.g. `cloud-deploy/references/{aws,gcp,azure}.md`), bundled scripts that do
real computation, output templates, and orchestration logic. Claude pulls in
each layer only when it's needed:

1. **Metadata** (name + description) — always in context. The trigger.
2. **`SKILL.md` body** — loaded when the skill triggers.
3. **Bundled resources** — fetched as needed; scripts can run without ever
   being loaded into context.

The result is a unit of capability that can be reused thousands of times across
prompts, by you or by anyone you share it with.

---

## How benchmarking works (the part that wasn't clear)

The skill **is** the variable. Test cases stay fixed; what changes is the skill
content itself — `SKILL.md` body, frontmatter, scripts, references.

Each round of editing is an **iteration**. Iteration 1 runs your draft against
the test cases. You review. You edit the skill. Iteration 2 reruns the **same**
test cases against the **new** skill content. The viewer shows you the diff in
behavior side by side, plus pass-rate / time / token deltas with mean ± stddev.

Two more places where variants get compared:

- **Within an iteration: vs. a baseline.** Each test case runs twice — once
  with the skill, once without it (or against a snapshot of the prior version
  if you're improving an existing skill). This isolates the skill's
  contribution from what Claude could do unaided.
- **Across versions: blind A/B.** Point the comparator at two skill versions
  and an independent agent picks a winner without knowing which is which —
  then an analyzer reads both skills and both transcripts to explain *why* the
  winner won.

And one place where the variants are generated automatically:

- **Description optimization.** The trigger description is the only thing
  Claude sees when deciding whether to consult a skill. The optimizer proposes
  rewrites of the description, scores each on a held-out split of trigger
  queries, and returns the best one.

So: yes, you absolutely vary skill content between runs — that's the whole
point. Benchmarks measure whether your edits actually improved things, on
prompts you don't get to peek at the moment of edit.

---

## What you can ask for

Each example shows a prompt you might type, what skill-creator will do, and why.

### "Help me make a skill that drafts onboarding plans for new hires."
**Behavior:** Interviews you on intent, edge cases, input/output formats, and
success criteria. Drafts a `SKILL.md`, proposes 2–3 realistic test prompts, and
runs the loop with you.
**Reason:** Skills get reused across many prompts. Pinning down intent up front
prevents you from iterating on the wrong target.

### "Here's a skill I already wrote — make it better."
**Behavior:** Skips the interview, snapshots your current version as the
baseline, and goes straight into the iterate loop. Each round it edits the
skill, reruns the same evals, and lets you compare the new outputs against the
snapshot.
**Reason:** When a draft already exists, value comes from measuring change, not
re-deriving the goal.

### "Run my skill on these test cases and show me the results."
**Behavior:** Spawns parallel runs (with-skill and baseline), captures timing
and tokens, grades outputs against assertions, and opens an HTML viewer with
two tabs — **Outputs** (click through each case, leave inline feedback) and
**Benchmark** (pass rates, time, tokens, deltas, per-eval breakdowns).
**Reason:** Eyeballing one output is easy. Spotting regressions, overfitting,
and high-variance evals only shows up across many runs.

### "I think v2 is better than v1 — prove it."
**Behavior:** Runs the **blind comparator** — an independent agent receives
both outputs unlabeled and picks a winner against a generated rubric. A
post-hoc analyzer then "unblinds" and explains specifically what made the
winner win and what the loser is missing.
**Reason:** Knowing which version produced which output biases judgment. Blind
comparison gives a cleaner signal when versions look close.

### "All three test runs ended up writing the same helper script."
**Behavior:** Treats that as a strong signal to bundle the script into the
skill itself (under `scripts/`) and update `SKILL.md` to point at it. Reruns
the evals to confirm the skill is now faster/cheaper.
**Reason:** Skills don't have to be prose-only. Moving repeated work into
deterministic, bundled code is one of the biggest wins available.

### "Claude isn't picking up my skill when it should."
**Behavior:** Generates ~20 realistic trigger queries (a mix of should-trigger
and near-miss should-not-trigger), lets you edit them in a browser, then runs
the **description optimization loop** — proposing rewrites, re-testing each on
a held-out split, picking the best, and updating the frontmatter for you.
**Reason:** Under-triggering is almost always a description problem, not a
body problem. The description is the only signal Claude has when deciding
whether to consult the skill at all.

### "Just vibe with me, I don't need a benchmark."
**Behavior:** Skips the formal eval scaffolding and iterates qualitatively.
**Reason:** Subjective skills — writing voice, design taste, tone — don't
benchmark well. Human review is the right tool there.

### "Package this up so I can install it."
**Behavior:** Bundles the finished skill into a single `.skill` file.
**Reason:** Distribution is its own step; the loop above is about getting the
skill right first.

---

## Capabilities at a glance

| Capability | What it does |
|---|---|
| **Interactive authoring** | Interviews on intent, drafts `SKILL.md` and bundled scaffolding |
| **Parallel test runs** | With-skill vs. baseline, in subagents, organized per iteration |
| **Cross-iteration benchmarking** | Same evals re-run as you edit; pass rate / time / tokens with mean ± stddev and deltas |
| **HTML eval viewer** | Click-through outputs, inline feedback, prior-iteration diff, benchmark tab |
| **Grader agent** | Checks each assertion with cited evidence; also flags weak assertions and missing checks |
| **Blind comparator + analyzer** | Rigorous A/B between two skill versions, plus a "why it won" writeup |
| **Description optimizer** | Generates trigger queries, runs a held-out optimization loop, returns the best description |
| **Repeated-work detection** | Spotting that runs all reinvent the same helper, and bundling it into `scripts/` |
| **Packaging** | One installable `.skill` file when you're done |

---

## The loop, in one breath

> Decide what the skill should do → draft `SKILL.md` and any bundled scripts /
> references → run realistic test prompts (with skill *and* baseline) → review
> outputs and benchmark side-by-side → edit the skill → rerun the **same**
> evals against the **new** skill → repeat until you're happy → optionally
> tune the description for triggering → package.

Drop in or out at any step. The skill content is what changes between rounds —
that's how you can tell whether each edit actually made things better.
