# Documentation layout

Follow this to give a repository a documentation structure with a
small always-loaded entry file, layered references beneath it, one owner per fact, and checks that keep it that way.
Paths below are examples; use the project's own folder names. Auditing guides against their sources is out of scope.

## The principle

An agent pays for every byte it reads. Documentation is therefore organized by **how often it must be read**, and
every fact has **exactly one home**: the place a script can check, or the place nothing else could replace. Anything
else is a copy, and copies rot because nothing measures them.

Four questions decide where a sentence goes:

1. Must every session know it, or does only one kind of task need it? → entry file or deeper layer.
2. Can a script produce or prove it (lists, numbers, signatures, commands)? → generated or checked, never hand-copied.
3. Is it about one symbol (what a function does, what a field means)? → that symbol's doc comment, where the editor and
   the lookup show it; a guide links the symbol.
4. Does it explain *why* or how parts work together (rationale, trade-offs, pitfalls)? → hand-written prose in a guide;
   no script replaces it.

## The layers

| Layer | Example path | Loaded | Holds | Size |
|---|---|---|---|---|
| 0. Entry file | `AGENTS.md` (with `CLAUDE.md` pointing to or mirroring it) | every session | rules, invariants, routing | ≤ ~6 KB |
| 1. Indexes | `docs/Architecture.md`, `docs/Commands.md` | on demand, often | one line per guide or command | ≤ 3–12 KB |
| 2. Guides | `docs/<Area>/<System>.md` | one section at a time, when touching that system | explanation, contracts, pitfalls, steps | capped per guide and per system; ≤ ~4 KB per section |
| 3. Generated reference | `docs/generated/*` | through a query tool only | API, facts, tables, catalogs | unbounded, never read whole |
| 4. Plans | `docs/plans/*` (any name) | when working that plan | proposals, runbooks, notes | uncapped, isolated |
| Root | `README.md` | humans | what the project is, pointer to layer 0 and 1 | tiny |

### Layer 0 — the entry file

This is the only file paid for in every session, so it holds only what is **wrong to not know** before touching code.

Keep:

- **Project:** two or three sentences — what it is, the stack, where output goes, what counts as a correctness check
  (tests, typecheck, build), and any standing policy (e.g. "no save migrations yet").
- **Commands:** the five or six used daily, one line each, then a link to the full commands reference.
- **Architecture:** the core contract in a paragraph, then the three to five invariants that most often cause wrong
  code, each with a link to the guide that owns it. Then one link to the guide index, in the first screen of the
  section.
- **Rules:** non-negotiable constraints, each naming the check that enforces it.
- **Conventions:** naming and style rules that a check cannot fully decide, kept short; when a check exists, point at
  it instead of restating it.
- **Workflow pointers:** where content-authoring guides live, how to update docs after a change ("edit the guide,
  regenerate, check"), and the shared guide shape in one line, so new guides follow it.

Remove:

- Full command lists, system-by-system descriptions, helper inventories, PR checklists — anything that has a checked
  home elsewhere. Replace with a link.
- History, rationale essays and tutorials. They belong in guides or plans.

Rule for cutting: **every paragraph removed must already exist, checked, somewhere else.** If it does not, move it
there first, or leave it.

### Layer 1 — indexes

Indexes are routing, not explanation. One line per item: title, link, one sentence.

- **Guide index:** generate it from the guides themselves (title plus the first sentence of each guide's "What it is"
  section). A weak index line is fixed by improving the guide's opening, never by hand-editing the index. Leave counts
  (symbols, files, entries) out of generated indexes: they change with every addition and the diff says nothing.
- **Commands reference:** one entry per script in the build manifest (`package.json`, `Makefile`, `justfile`...),
  grouped by purpose (development, build, verification, content, docs, internal), with flags and when to run it.
  Internal building blocks are listed too, marked internal, so the set stays complete.
- **Task-specific indexes** (e.g. a content-authoring index) when a whole family of how-to guides exists.

### Layer 2 — guides

One guide per system or per authoring workflow. A guide explains what code can't say for itself: why the system is
built this way, its invariants, how its parts connect and how to extend it. Each system guide follows the same shape so
both readers and checks can rely on it:

- an H1 title;
- **What it is / Purpose:** the opening sentence doubles as the index line;
- **Files:** the paths involved; they are also what maps the guide to its sources for the audit;
- **How it fits together**, **Invariants**, **Extending it**, **Pitfalls**;
- links to generated facts instead of written-out numbers.

What one declaration does, its parameters and options go in its doc comment, which the generated reference and the
lookup serve; the guide links the symbol. Authoring guides use steps instead of the system sections.

Split by system first: if a guide covers two systems, it becomes two guides. Then by question: agents read a guide one
section at a time, so **a section answers one question**. Every guide has a byte cap, and every section's own text
(heading to the next heading, subsections excluded) has one too, around 4 KB. An oversized section becomes subsections
with their own headings, not a shorter section with the explanation cut. A section that must stay larger gets a named
exception with a reason, and an exception it no longer needs is an error, so exceptions only disappear.

Per-guide caps alone leak: splitting a guide is a reason to give each half a new cap, and the total grows. So every
guide also belongs to a **system** with one shared cap that its guides' caps must fit. A split guide shares its parent's
budget, and raising one cap takes the same amount off another guide in that system.

Don't keep a per-item list in a guide when the items can describe themselves: one bullet per test script, per command or
per file kind becomes a required `description` field in each item and a generated list (layer 3) the guide links.

Keep two families apart when they serve different readers: architecture guides (how the engine works) and authoring
guides (how to add content, with samples).

### Layer 3 — generated reference

API signatures, numeric facts, catalogs, rule tables: whatever the code already knows. Generate it, commit it, and
check that it is current (a hash lock or regenerate-and-diff). Because it is large:

- never ask an agent to read it whole;
- provide a lookup command (`find <term>`, `--module`, `--list`) that answers in a few hundred tokens, parsing the
  committed output so no build is needed;
- guides cite it by anchor (`Facts.md#some-fact`) rather than copying values;
- mark it generated and diff-less (`.gitattributes`: `linguist-generated=true -diff`), so diffs and pull requests don't
  make agents read it either; the staleness check proves it current.

### Reading by section

The same lookup serves guides, so an agent jumps to the part it needs instead of loading a whole file:

| Command | Answers |
|---|---|
| `toc <guide>` | the headings, with anchor, line range and bytes of each section |
| `section <guide>#<anchor>` | one section with its subsections |
| `search <words>` | the best-matching sections across all documents, ranked by their own text |
| `for <source file>` | the guides mapped to a source, and the sections naming it |
| `symbol <Name>` | the generated API entry, and every section naming the symbol |
| `candidates` | guide tables and lists that restate code, largest first: the work list for moving prose into scripts or doc comments |

Give every command `--json`. Then make the cheap path the default one with an **agent read hook**: refuse a whole read
of the generated reference always, and the first whole read in a session of any document over a threshold (e.g.
20 KB), answering with its table of contents. A second whole read is allowed (for editing), a read with an offset or
limit never refused, and any failure of the hook lets the read through. Mention the lookup in the entry file.

### Layer 4 — plans

Plans, runbooks, reviews and notes live in one directory with a hand-written index giving each file a status
(proposed, active, runbook, notes). A finished plan is **deleted**, not marked complete: what still matters has moved
into a guide, and version control keeps the rest. A plan the index marks done is an error. They name files that do not
exist yet, so their inline paths are exempt from path checks, but links and anchors are still checked. **Guides and the entry file never link plans**: a plan is
temporary, and a fact a guide needs is copied into the guide when the plan lands.

### Root

Only the entry file(s) and `README.md`. The README says what the project is and links layer 0 and the guide index.
Any other root `.md` is a misplaced plan.

## The checks that hold the structure

Organization without checks decays back to one large file. Build these, in roughly this order:

| Check | Fails when | Protects |
|---|---|---|
| file sets | a `.md` exists outside every checked set | nothing escapes the other checks |
| links and anchors | a link or `#anchor` does not resolve, anywhere | every layer |
| inline paths | a path in backticks names a missing file (except in plans) | guides, entry file |
| weight | a capped file, guide section or system exceeds its byte budget, a guide has no cap or system, or an exception is no longer needed | layers 0, 1 and 2 |
| stale | a generated file differs from what the generator would write | layers 1 and 3 |
| index | a guide is missing from its index | layer 1 |
| commands | build-manifest scripts and the commands reference differ as sets, either way | commands reference |
| guide shape | a guide lacks its title or "What it is" section | generated index |
| plans | a plan is not in the plans index, the index marks a plan done, a guide links a plan, or the root has a stray `.md` | layer 4, root |
| facts | a guide writes a number that is a generated fact | layer 3 ownership |
| duplicate | a guide table restates a generated table (recognised by its header shape) | layer 3 ownership |
| restates-summary | a guide row, bullet or paragraph naming a symbol mostly repeats the symbol's doc-comment summary | doc-comment ownership |

Supporting rules:

- **Budgets live in a data file** (path → max bytes → why → system, one section cap with named exceptions, and one
  cap per system). Caps only shrink; raising one needs a stated reason in the commit and, inside a system, an equal cut
  elsewhere.
- **A `--stats` mode** prints every checked file with bytes and approximate tokens (bytes / 4), largest first, so sizes
  are measured, not guessed.
- **No baselines for drift.** A check that a script can prove is fixed, not silenced. If a baseline is needed to adopt
  a check, it must only ratchet down and be deleted when empty.
- **Prefer a code check over a prose rule.** When a convention becomes a script (e.g. "no raw random outside the
  helper"), the entry file shrinks to a pointer to that check.
- All checks run in the project's single pre-merge command.

## Migration steps for an existing repository

Each step is one independently green change.

1. **Measure.** List every `.md` with its size and whether anything checks it. Estimate how much of the entry file
   restates something that exists elsewhere.
2. **Put everything under the check.** Add file sets, link/anchor/path checks and the weight check; freeze the entry
   file's current size as its cap. Fix the broken links found, do not baseline them.
3. **Commands reference.** Write it, add the set-equality check, then cut the entry file's command list to the daily
   few and lower its cap.
4. **Generated guide index.** Give every guide a "What it is" opening, generate the index from it, add it to the
   staleness lock, cap it small. Then cut the system list from the entry file to one link.
5. **Lookup tool** for the largest generated reference, documented in the commands reference; then extend it to guide
   sections (`toc`, `section`, `search`) and add the read hook.
6. **Cap every guide, every section and every system.** Freeze current sizes; assign each guide a system whose cap is
   the sum of its guides; list the oversized sections as exceptions, then split them into subsections (and move
   one-symbol detail into doc comments) until the exception list is empty.
7. **Plans out of the root,** with an index and the plans check. Rewrite inbound links; let the link check find misses.
8. **Optional:** turn conventions into code checks and prose claims into test assertions the guides can cite.

## What not to automate

Rationale, trade-offs, tutorials and authoring advice. Scripts absorb restatement — lists, numbers, signatures,
indexes — which is most of a bloated entry file but only a small share of good guide prose. Do not delete
explanation to hit a budget; move it down a layer instead.

## Done when

- The entry file is within its budget and contains no list that lives elsewhere.
- Every `.md` in the repository is in a checked set; the root holds only the entry file(s) and the README.
- The guide list, the command list and the API each have one source and a command or index that finds them.
- Every guide, section and system is within its cap with no section exceptions, and agents read guides by section.
- Generated files are hidden from diffs, and guides follow the shared section shape.
- The pre-merge command runs every check above and is green with no drift baseline.
