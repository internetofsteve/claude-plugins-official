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

## A worked example, end to end

Suppose you process vendor invoices weekly and want a skill that pulls
`vendor`, `invoice_number`, `date`, `total`, and `line_items` out of PDF
invoices into a JSON file. Here's what skill-creator actually does, step by
step.

### 1. Interview

You: *"Make me a skill for parsing invoices into JSON."*

skill-creator asks: which fields matter, how to handle multi-page invoices and
foreign currency, what the output shape is (one JSON per PDF? a batch?), do
you have sample invoices to point at, and do you want test cases (yes — output
is objectively checkable, so it's worth benchmarking).

**Why:** pinning scope here prevents iteration 2 from arguing about whether
handwritten totals were ever in the spec.

### 2. Draft

skill-creator writes a minimal first version:

```
invoice-extractor/
├── SKILL.md              frontmatter + prose workflow
└── evals/
    ├── evals.json        3 test prompts, no assertions yet
    └── files/            3 sample invoices you provided
```

No bundled scripts yet. Just instructions and the test prompts.

**Why:** ship the simplest thing first, let the test cases reveal what
scaffolding it actually needs.

### 3. Run iteration 1 (and draft assertions while it runs)

skill-creator spawns **six subagents in parallel** in one turn — three with
the skill, three without (the baseline). Each gets the same prompt
("extract fields from `invoice-N.pdf`") and saves its outputs to:

```
invoice-extractor-workspace/
└── iteration-1/
    ├── multi-page-invoice/
    │   ├── with_skill/outputs/
    │   └── without_skill/outputs/
    ├── foreign-currency-invoice/
    └── single-page-invoice/
```

While the runs execute, skill-creator drafts assertions per test case and
shows them to you:

- *Output is valid JSON*
- *Output contains all 5 required fields*
- *`total` matches the printed total on the invoice*
- *`line_items` length matches the visible line count*

**Why:** parallel runs surface variance and let you see what the skill adds
*over* Claude unaided. Drafting assertions during the wait turns idle time
into setup for the grader.

### 4. Grade and aggregate

A grader subagent checks each assertion against each output and writes
`grading.json` with cited evidence. An aggregation script rolls everything
into `benchmark.json`: per-assertion pass rate, time, tokens, mean ± stddev,
deltas vs. baseline.

Hypothetical numbers from this round:

| Config | Pass rate | Avg time | Avg tokens |
|---|---|---|---|
| with_skill | 78% | 14s | 32k |
| without_skill | 52% | 11s | 18k |

The analyst pass flags a pattern: *"All 3 with-skill runs failed
'`total` matches printed total' on the multi-page invoice — totals appear on
page 3 and the skill is only reading page 1."*

### 5. View results and leave feedback

skill-creator opens an HTML viewer in your browser:

- **Outputs tab**: click through each test case, see the JSON the skill
  produced rendered inline, leave free-text feedback per case.
- **Benchmark tab**: pass rates, timing, token deltas, per-eval breakdowns,
  analyst notes.

You write *"totals on multi-page invoices are wrong"* on the multi-page case,
leave the others blank, click "Submit All Reviews."

**Why:** aggregate stats hide patterns. The viewer is where you spot
non-discriminating assertions ("passes 100% in both configs"), flaky evals
("50% ± 40%"), and time/token tradeoffs.

### 6. skill-creator improves the skill

It reads `feedback.json` and also rereads the transcripts. It notices that
all three with-skill runs independently wrote a similar helper to walk every
page looking for `"Total:"` — a strong signal to bundle that work.

It edits the skill:

```
invoice-extractor/
├── SKILL.md              now references the helper, with reasoning
└── scripts/
    └── find_total.py     walks all pages, returns largest "Total: $X" match
```

The `SKILL.md` rewrite explains *why* the script exists rather than slapping
an `ALWAYS USE THIS` directive on it — the skill writing guide is explicit
that "explain the why" beats rigid musts.

**Why:** when independent runs reinvent the same wheel, moving that work into
deterministic, bundled code is one of the cheapest, most reliable wins
available.

### 7. Run iteration 2 and compare

Same evals, new skill content. Outputs land in `iteration-2/` next to
`iteration-1/`. Viewer reopens with `--previous-workspace iteration-1` so each
test case shows the new output up top and the previous output collapsed below
for diffing. Your previous feedback is shown under the textbox so you can
check whether your complaint was actually addressed.

Hypothetical results:

| Config | Pass rate | Avg time | Avg tokens |
|---|---|---|---|
| with_skill | 96% | 9s | 22k |
| without_skill | 52% | 11s | 18k |

Multi-page total assertion now passes on all 3 runs. The script also made
runs *faster and cheaper* because each agent no longer has to derive the
helper from scratch.

### 8. Package

You're happy. Skip optional description optimization (your trigger is fine).
Run `package_skill.py` and get an `invoice-extractor.skill` file you can hand
to teammates.

### What persists, what doesn't

The workspace lives on disk forever — every iteration's skill snapshot,
outputs, transcripts, grading, feedback, and `benchmark.json` are all there
to dig back into. What *doesn't* exist today is anything that automatically
surfaces that history when you open the same skill weeks later: the next
session won't read iteration-1's feedback unless you point it there
yourself.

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
