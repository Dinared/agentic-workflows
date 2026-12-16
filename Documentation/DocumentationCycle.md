# Documentation cycle: a portable playbook

A project-independent description of a documentation workflow that keeps hand-written guides honest against the code.
It was built in a TypeScript project (scripts in `tools/`, guides in `References/`), but the method does not depend on
the language. Copy this file into a new project, adapt the names in [Adapting it](#adapting-it), and build the pieces
in the order given in [Rollout](#rollout).

The one rule:

> **If a script can prove a document disagrees with the code, that is a bug**, reported as an error that names the
> fix. Drift a script cannot prove (stale rationale, outdated advice) is a **review** problem, handled by a queue, and
> never pretend-checked.

---

## 1. The pieces

| Piece | Kind | Job |
|---|---|---|
| Guides | hand-written Markdown | one guide per system, in a shared section shape (§5) |
| Guide index | hand-written Markdown | lists every guide with a one-line summary; agents read it first |
| Guide map | derived + JSON | each guide maps to the source paths it names; the JSON keeps only exemptions with a reason |
| `docs:check` | read-only script | proves guides, comments and generated files agree with the repo; fails on drift |
| `docs:generate` | explicit script | writes the generated reference and the API lock from the code |
| Generated reference | committed Markdown | API, structural tables and fact values derived from code, never written by hand |
| API lock | committed JSON | normalized signatures, hashes of generated files and of mapped guides |
| `docs:audit` | fingerprint script | review queue in two tiers: guides whose named declarations changed shape (now) or body (weekly) |
| Audit replay | script over history | replays the trigger rules on past commits and counts useful vs idle triggers |
| Sweep schedule | CI job | opens the weekly body-sweep issue |
| Review ledger | committed JSON, script-written | per guide: when it was reviewed and the content id of every source checked |
| Budgets | committed JSON | byte cap per guide, per guide section and per system; caps only shrink |
| Lookup | read-only script | one section, one symbol or the guides of one source, instead of a whole file |
| Read hook | agent hook | refuses whole reads of large documents and answers with their table of contents |
| Baseline | JSON, normally absent | accepted drift while it is being paid down; may only shrink |

Properties that make it work:

- **Read-only checks.** `docs:check` never rewrites anything. Generation is a separate, explicit command.
- **Generated files are committed**, so agents can read them without running anything. A stale generated file is an
  error. Mark them generated and diff-less (`.gitattributes`: `linguist-generated=true -diff`, also for the lock and
  the ledger) so `git diff`/`git log -p` and pull-request views don't make agents and reviewers read megabytes of
  lock-file diff; the check, not the diff, proves them current.
- **Deterministic output.** No line numbers, timestamps or absolute paths in generated files or the lock; identical in
  every clone and in CI. Pin the compiler/parser version the generator relies on; a bump is a documentation change.
- **Every error names the edit**: which file to change and which command regenerates the rest. Offer `--json` output
  for agents.
- **Exit codes:** `0` clean, `1` drift (or generator refused), `2` the tool itself failed.

---

## 2. The checks (`docs:check`)

Implement what applies; each is cheap on its own.

| Check | Finds | Fix |
|---|---|---|
| link | relative Markdown link or `#anchor` that does not resolve (GitHub anchor rules, explicit `<a id>` too) | fix the link or add the anchor |
| path | inline-code path under a known root (`src/`, `tools/`, docs root) that does not exist; globs must match something | fix the path |
| index | a guide its index does not list | add it to the index |
| weight | a document, guide section or system over its byte cap, a guide with no cap or system, or a cap exception no longer needed | cut the prose, or split the file or section |
| command | a build-manifest script missing from the commands reference, or an entry with no script | add or remove the entry |
| plans | a plan missing from the plans index, a plan the index marks done, or a stray root `.md` | index it, delete the finished plan, or move the file |
| plan-ref | a guide that links or names a plan | move the text into the guide, or drop the reference |
| shape | a guide missing required sections (e.g. *What it is*, *Files*) | add the section |
| map | a map that lists guides by hand, or an exemption that matches nothing or has no reason | correct the map |
| unmapped | a source file in a covered area with no guide and no exemption | map it, or exempt it with a reason |
| symbol | `{@link Symbol}` (in guides and comments) that is unknown, ambiguous or internal | link the public symbol |
| stale | a generated file, the lock, or the pinned compiler version is out of date | run `docs:generate` |
| api | an exported symbol changed without the lock being regenerated | update the mapped guide, then `docs:generate` |
| duplicate | a guide table that restates a generated table (recognised by header shape, e.g. *Command* + *Does*) | link the generated table |
| restates-summary | a guide row, bullet or paragraph naming a symbol whose words are mostly that symbol's doc-comment summary | drop it and link the symbol, or say what the summary doesn't |
| ambiguous-name | a bare name in a guide (`Eat`) that matches more than one declaration in its mapped sources | qualify it (`Person.Eat`) |
| fact | a number that *claims* a fact value (see §4), or an unresolved `{{fact:id}}` | link the fact anchor |
| fact-value | a fact whose value the generator can't read | give the constant a literal value, or make its module import-safe |
| tags | a mapped public symbol missing a required doc-comment tag | annotate the declaration |
| asserts | an `@asserts <id>` comment naming no test assertion | add the assertion to a test script |
| lookup | the generated reference no longer parses the way the lookup expects (anchors, counts) | regenerate |
| baseline | a baseline entry that no longer matches a problem | regenerate the baseline (it shrinks) |

Only treat inline code as a path when it starts with a known root. Bare names (`Clock.ts`) are symbols or prose;
guessing produces false positives.

---

## 3. The API lock and the mapped-guide gate

This is what stops the lock from becoming a rubber stamp.

1. `docs:generate` stores every exported symbol's **normalized** signature (whitespace collapsed, no positions, no
   checkout path) plus a hash of every mapped guide.
2. When a signature changes, `docs:check` reports `api` on the source and **names the mapped guide(s)**.
3. `docs:generate` **refuses** to update the lock if none of those guides changed since the last generate. A guide
   new to the lock counts as changed. `--force` is the deliberate, reviewable override.

**Derive the map from the guides.** A hand-kept source → guide list drifts from the guides' *Files* sections. Instead,
map each guide to every source file it names outside code fences: an inline-code path, a glob (every file it matches)
or a link. A bare directory names nothing. Keep only the exemptions by hand, and never map an exempt file:

```json
{
  "exempt": [
    { "source": "src/content/**", "reason": "content, described by the content guides" }
  ]
}
```

So a guide names a source's path, in its *Files* section, exactly when it describes that source. A guide that names a
class but not its file is not mapped to the file. A glob is for a guide about the whole directory, since the `api` gate
names every mapped guide; otherwise list the files (`src/ui/{Menu,Panel}.ts` is fine). The audit (§6) queues a mapped
guide only when something the guide *names* changes, so a broad mapping costs little.

---

## 4. Facts: numbers live in one place

- A constant owns a fact with a `@fact <id>` tag. A tiny entry script imports only pure constant modules and prints
  their values as JSON; the generator writes them to `Generated/Facts.md`, one stable anchor per fact.
- Guides **link** the anchor (`` `Clock.TURN_SECONDS` ([Facts](../Generated/Facts.md#clock.turn_seconds)) ``) or use a
  `{{fact:id}}` token; they never restate the value.
- The `fact` check flags a number only when it **claims** a fact, in two detectable shapes: the fact's value with its
  unit beside it ("3 seconds"), or the value right after the fact's symbol (`` `TURN_SECONDS` (3) ``). Everything else
  (steps, exit codes, examples) is prose. Flagging every numeral buries the real claims; paraphrases are left to review.

The same principle applies to every **structural** claim the code can derive (what is saved, setting defaults, which
stage a hook runs in, a field's subject type): generate the table from the code, and make guides link it. The
`duplicate` check stops a guide from restating it.

Lists that live in data are generated the same way:

- **A registry in code** (the commands a test harness accepts, the events a module emits): keep each entry's usage and
  description as string literals, so the generator reads them from the syntax tree without running anything.
- **A folder of data files** (test scripts, fixtures, content packs): give every file a required `description` field and
  generate the list from it. Generation refuses a file without one, so a new file can't be added undocumented, and the
  guide links the list instead of keeping one bullet per file. Make sure nothing *behaves* differently because of the
  field (e.g. a test runner that scans the whole file for names must skip it).

---

## 5. Guide shape and comment coverage

A guide explains what code can't say for itself: why the system is built this way, its invariants, how its parts
connect and how to extend it. What one declaration does, its parameters and options belong in its doc comment, which
the generated reference and the lookup already serve, and which changes in the same commit as its code. Give every
system guide the same sections, each answering one question:

- **What it is** (its first sentence is the guide's index line) and **Files** (the paths that build the map, §3);
- **How it fits together**, **Invariants**, **Extending it**, **Pitfalls**.

Every name moved out of a guide into a doc comment is also one fewer audit trigger (§6). The `restates-summary` check
catches the leftovers.

Doc comments are a source for the generated reference, not a substitute for guides. Require, for mapped public
symbols:

- every exported class/function/type: a summary;
- domain-specific fields: the tags your generator needs (e.g. `@subject`, `@stage`, `@saved`, `@fact`);
- never `@internal` added just to escape the requirement.

Generate a gap report (`Generated/Comments.md`); when it is empty, the debt is paid.

`@asserts <id>` links a comment's behavioural claim to a named assertion in a test script. The check only proves the
id exists; the test proves the behaviour. Use it sparingly, for claims a guide states in prose.

---

## 6. The staleness audit (`docs:audit`)

The part scripts cannot prove: is the prose still right?

### A guide describes what it names

Queueing a guide whenever any mapped source changes re-opens broad guides on almost every commit, and reviewers learn to
rubber-stamp. Queue on what the guide **claims** instead:

- Split every mapped source into **units**: each declaration (function, class, each member, type, exported variable)
  plus one `(module)` unit for the code outside them. A file that isn't code (templates, styles, data) is one `(file)`
  unit.
- **Fingerprint** each unit twice, with comments, formatting and imports stripped: its **shape** (signature, the keys of
  a parameter object, the exported type, enum members, values of exported constants) and its **body** (the rest).
  Comment and formatting changes then never queue anything.
- A changed unit queues a guide when the guide:
  - names the declaration in inline code or a `{@link}`, whole (`Clock.Tick`) or by a last part that is **unique**
    among the guide's mapped sources (`Tick`); the `ambiguous-name` check makes the guide qualify any other bare name,
    so no trigger is lost;
  - names the file, and the change is its `(module)`/`(file)` unit;
  - names the file and none of its declarations, and an export was added or removed.
- A mention that only sits inside a link to a generated table (facts, rulebooks, settings...) is skipped: `docs:check`
  already proves it.
- A change the guide never names leaves it alone: it makes no claim about it. To be told when something changes, name
  it.

### Two tiers: shape now, body weekly

A body-only change rarely makes a guide wrong, so it shouldn't stop a pull request:

- **Shape tier** (the default queue): shape changes. The pre-merge command runs `docs:audit --fail` on it, so the pull
  request that changes a signature reviews the guide.
- **Body tier** (`--tier body`): body-only changes, collected for a **weekly sweep**. A guide whose whole point is what a
  body does (e.g. lighting rules) opts a declaration into the shape tier with a marker after its name
  (`<!-- behaviour -->`).
- **Drift guard:** a body entry older than a limit (e.g. 14 days, aged from the earliest unreviewed source commit;
  uncommitted changes are age 0) fails `--fail` too. Drift can be late, never ignored.
- A scheduled CI job opens the sweep as an issue every week, naming its branch (`audit-YYYY-WW`).

`--plan` groups the queue **per guide**, lists the changed units of each source with their age, and suggests a review
mode:

- **solo**: a few changed units (e.g. three or fewer); the lead reads them and records. No agent.
- **guide**: one reviewer (agent) per guide with all its changed sources together.
- **split**: only for many changed sources (e.g. > 8) or a source too large for one context; split by topic.

### Measure trigger rules before changing them

Every trigger rule is a trade between missed drift and wasted reviews, so measure it. A replay script runs the rules
over every past commit and joins each trigger with its pull request's review: **useful** when the guide's prose changed
in that review, **idle** when only its ledger entry did. A new rule must show, on the same replay, fewer idle triggers
and no lost useful ones. In the original project, queueing on named declarations instead of any mapped change cut 867
reviews to 338 over a month; the unique-name, shape/body and export-change rules then lowered idle triggers again
(202 → 193) while keeping every useful one.

### The review ledger

A guide that is already correct gets no edit, so the queue needs a record of the review itself. `docs:audit --record`
writes, per guide, the review time and the **content id of every mapped source as reviewed** (the git blob id, or any
content hash). The queue compares each source on disk, uncommitted changes included, with that id.

- A content id depends only on the content, so rebases and squash merges keep reviews valid.
- `--record` records the **staged** content (what the commit will contain) and refuses while a source has unstaged
  changes. So the review goes **in the same commit as the change**: stage the sources, check the queue, correct and
  record the queued guides, and commit sources, guide and ledger together. A feature pull request has no separate
  audit commit; one found there was missed while committing and is folded in with a fixup.
- After a rebase, re-audit only the guides whose sources changed on the base itself.
- `--record` with guide paths records only those; `--all` records every mapped guide. Without arguments it records the
  current queue (`--tier body` for the sweep's).
- Written only by `--record`, never by hand. A source added to the map after the review is "not in the review" and
  re-queues the guide; an id the clone lacks (a shallow clone) is reported, not guessed.
- Editing a guide never clears its queue entry by itself: record it once the review is done. Recording a guide nobody
  reviewed is a lie.

---

## 7. The audit run (runbook)

Two runs, one per tier.

**In a feature commit** (the shape tier, every change):

1. Stage the source changes.
2. `docs:audit` against the staged state; for each queued guide, read the changed units and correct the guide.
3. `docs:audit --record <guides>`; stage the guides and the ledger with the sources; commit them together.

**The weekly sweep** (the body tier):

1. Branch `audit-YYYY-WW` off an up-to-date main; clean tree; baseline checks green.
2. `docs:audit --tier body --plan` → work list, one unit per guide.
3. Review each unit in its mode. Reviewers are **read-only** and return structured findings; the lead edits, so each
   guide keeps one voice.
4. Lead validates every finding against the source, resolves duplicates/contradictions across guides, applies edits.
5. `docs:generate` (if needed), `docs:check`, full checks. Verify the diff is documentation only (no code lines).
6. `docs:audit --tier body --record`, then **one** commit with every guide edit and the ledger, and one pull request.
7. `docs:audit --tier body` → queue empty.

Reviewer prompt (one per unit):

```text
You are fact-checking documentation against source code. Do NOT edit any file.
Guide: <guide>   Changed sources: <sources>   Section: <section or "whole guide">

1. Read each source: defaults, invariants, ordering, edge cases, persistence, errors, caller obligations.
2. Read the guide (and the guides it links for this area).
3. Classify every claim about these sources: confirmed / incorrect / missing / stale / unclear.
4. Ignore what the generated reference already proves (signatures, defaults, tables, ids)
   unless the prose contradicts it. No style preferences.

Output JSON only:
{ "guide": "...", "findings": [ { "source": "...", "kind": "incorrect|missing|stale|unclear",
  "guideLine": 0, "guideQuote": "...", "evidence": "file:line ...", "correction": "...",
  "confidence": "high|medium|low" } ], "checked": ["..."], "questions": ["..."] }

No findings is a valid result. Prefer "unclear" with a question over inventing a correction.
```

Guardrails: documentation only; no hand-edited generated files or ledger; no baseline growth to silence findings; no
invented facts (ambiguity becomes a question); no unrelated cleanups; if the *code* should change, keep the
guide honest about current code and report the code problem separately.

---

## 8. The baseline ratchet

For adopting the system in a project that already has drift:

- `docs:baseline` writes accepted problems keyed by **check + file** with a count and a hash of the messages, never
  by line number (lines move; the baseline should not).
- New drift fails. A fixed problem also fails until the baseline is regenerated, so it can only shrink.
- `docs:baseline` is the only command allowed to grow it, and any growth is justified in the commit message.
- When it reaches zero, **delete the file**: a missing baseline means no accepted drift.

---

## 9. Agent instructions (CLAUDE.md / AGENTS.md)

Put the short form where every agent reads it:

- Read the guide index, then the system's guide, before changing or leaning on a system; read one section through the
  lookup, not the whole file.
- When a system changes: update its guide, run `docs:generate`, then `docs:check`; review the queued guides and
  record them in the same commit as the change.
- Guides share one section shape (§5); per-member detail goes in doc comments, linked from the guide.
- A guide a script proves wrong is a bug: fix the guide, never silence the check.
- Numbers that are facts are linked, never written.

---

## Adapting it

| In the original | Replace with |
|---|---|
| TypeScript compiler API for exports/signatures | your language's equivalent (rustdoc JSON, Python `ast`/`inspect`, Go `go/doc`, Roslyn) |
| TSDoc tags (`@fact`, `@saved`, `@asserts`...) | your doc-comment syntax; keep the tag names |
| `References/Architecture/` + index | your docs folder and index |
| Domain tables (rulebooks, settings, save shape) | whatever structural facts your code defines: routes, config keys, DB schema, CLI flags, events |
| Play-harness assertions | your test framework's named assertions |
| Per-declaration fingerprints from the compiler API | any parser that yields top-level and member declarations with their spans |
| Git blob ids in the ledger | any content hash of the file |
| A Claude Code `PreToolUse` hook on `Read` | your agent's equivalent hook, or an instruction in the entry file |
| A Gitea Actions cron job opening the sweep issue | any CI schedule, or an agent scheduler |
| `.gitattributes` `linguist-generated=true -diff` | your forge's generated-file marker plus git's `-diff` |

## Rollout

Each step is useful alone; build in this order.

1. **Guides + index + required shape.** Links, paths and index checks. Add `docs:check` to the main check command.
2. **Guide map + coverage** (`map`, `unmapped`), with exemptions that carry reasons. Start the baseline here if needed.
3. **Generated API reference + lock + mapped-guide gate** (`stale`, `api`, `symbol`). Pin the compiler. Mark the
   generated files diff-less in `.gitattributes`.
4. **Facts and structural tables** (`fact`, `duplicate`), then **comment coverage** (`tags`, `asserts`).
5. **Staleness audit + review ledger + `--plan`**, queueing on named, fingerprinted declarations from the start, with
   unique bare names (`ambiguous-name`) and the shape/body split. Record reviews from staged sources, in the feature
   commit. Build the replay before tuning any trigger rule.
6. **Weekly body sweep**: the `--tier body` queue, the age limit in `--fail`, and the scheduled issue.
7. **Budgets** for every guide, guide section and system (`weight`), the **lookup** command and the **read hook**.
8. Pay the baseline to zero and delete it.
