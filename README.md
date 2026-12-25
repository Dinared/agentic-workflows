# agentic-workflows

Workflows for agentic coding. Each workflow is an **implementation guide**: it tells an agent (or a person) how to
build a set of references, scripts and checks *inside your own project*. The documents here are not the references
themselves. You point your agent at a workflow, and it creates the project-specific pieces the workflow describes.

## How to use a workflow

1. Copy the workflow file into your project (or give the agent its path or URL).
2. Ask the agent to read it, adapt it to your language and layout, and build it in the order the workflow gives.
3. Review what it produced: the references, scripts and agent instructions now live in your project, and you own them.

Do it in small steps. Most workflows have a rollout order, and each step is useful by itself.

## Workflows

| Workflow | What it builds in your project |
|---|---|
| [Documentation cycle](Documentation/DocumentationCycle.md) | Hand-written guides per system in a shared section shape, a guide index, a guide map derived from the paths each guide names, a generated API/facts reference, a read-only `docs:check`, generated lists from code registries and data files, a two-tier `docs:audit` queue that re-opens a guide only when something it names changes (shape changes in the pull request, body changes in a weekly sweep), a content-hashed review ledger recorded in the feature commit, a replay that measures trigger rules, and a baseline ratchet |
| [Documentation layout](Documentation/DocumentationLayout.md) | A small always-loaded entry file (`AGENTS.md`/`CLAUDE.md`) with byte budgets, generated indexes, per-system guides in a shared section shape, capped per guide, per section and per system, generated files hidden from diffs, a lookup that reads one section instead of a file (with a read hook that steers agents to it), isolated plans deleted when finished, and checks (file sets, links, weight, staleness, index, commands, plans, facts, duplicates) that keep one owner per fact |
| [Rules and rulebooks](Architecture/Rulebooks.md) | Decision points that are extended by adding small named rules instead of editing the code that asks: a rule and rulebook engine with one meaning for its return value, decisions written on a subject, shared and per-instance rules mixed by priority, staged operations, a structured trace that answers why something happened, a generated catalog, checks, and agent instructions for adding a rule |
| [Event gates](Architecture/EventGates.md) | Branching flows (quests, scripted scenes, onboarding, multi-step requests) declared as a graph of steps and ports, with named guards and effects, refusals that say why, a small saved state, a graph check, a source check, an exported graph, play tests, and an authoring loop where an agent writes one step at a time |
| [Request traces](ForTheBox/RequestTraces.md) | One structured log event per API request, listing every check that ran, which one failed and why: a per-request trace collector, outer middleware that writes the event, a rule runner that records results by itself, a one-line `Check` for legacy code, hooks for filters and model validation, tests, and a gradual rollout |

### Documentation cycle

Keeps hand-written documentation honest against the code. Anything a script can prove wrong fails the check and the
error names the fix. Anything it can't prove, such as stale reasoning, goes into a review queue. Language-independent;
the original was built in TypeScript.

**Sample prompts**

Assess a project first:

```text
Read Documentation/DocumentationCycle.md. Do not write anything yet. Survey this repository
and tell me how you would adapt the playbook here: the docs folder and index, the guide map,
the tool you would use to extract exported symbols (see "Adapting it"), which checks apply,
and which structural facts (config keys, routes, schema, CLI flags) should be generated.
```

Rollout step 1, guides and basic checks:

```text
Following Documentation/DocumentationCycle.md, implement Rollout step 1 only: create the guide
index and one guide per major system with the shared sections (What it is, Files, How it fits
together, Invariants, Extending it, Pitfalls), and a read-only docs:check script with the link, path, index and shape checks.
Add docs:check to the main check command. Write guides from the code; mark anything you are
unsure about as a question instead of guessing.
```

Later steps, one at a time:

```text
Continue the documentation cycle with Rollout step 2: derive the guide map from the source paths
each guide names, keep only exemptions in the map file, and add the map/unmapped checks. Exempt
generated and content directories with a reason. If existing drift is too large
to fix now, add the baseline as described in section 8.
```

```text
Implement Rollout step 3 of Documentation/DocumentationCycle.md for this project: docs:generate,
the generated API reference, the API lock, and the mapped-guide gate. Output must be
deterministic (no line numbers, timestamps or absolute paths). Pin the parser version.
```

Agent instructions:

```text
Add the short-form rules from section 9 of DocumentationCycle.md to CLAUDE.md (and AGENTS.md
if present), using this project's actual command names and docs paths.
```

Running the weekly sweep once the workflow is in place:

```text
Run the weekly body sweep following the runbook in section 7 of DocumentationCycle.md.
On an audit-YYYY-WW branch, use docs:audit --tier body --plan to build the work list, review
each unit with a read-only reviewer using the reviewer prompt, validate every finding against
the source before editing, then record the reviews and commit the guide edits and the ledger
together in one commit.
```

### Documentation layout

Organizes documentation by how often it must be read, so agents load little by default and every fact has exactly one
home. Lists, numbers and signatures are generated or checked; only rationale stays hand-written. Pairs with the
documentation cycle, which audits guide content; this workflow sets up the structure. Language-independent.

**Sample prompts**

Assess a project first:

```text
Read Documentation/DocumentationLayout.md. Do not write anything yet. Do migration step 1
(Measure): list every .md with its size and whether anything checks it, estimate how much of
the entry file restates something that exists elsewhere, and propose layer paths for this repo.
```

Migration steps, one at a time:

```text
Following Documentation/DocumentationLayout.md, implement migration step 2 only: put every .md
under the file-set, link/anchor, inline-path and weight checks, with budgets in a data file and
a --stats mode. Freeze the entry file's current size as its cap. Fix broken links; do not baseline them.
```

```text
Continue with migration step 3 of DocumentationLayout.md: write the commands reference, add the
set-equality check against the build manifest, then cut the entry file's command list to the
daily few and lower its cap.
```

```text
Implement migration step 4: give every guide a "What it is" opening, generate the guide index
from it, add it to the staleness check with a small cap, and replace the entry file's system
list with one link.
```

Checking the result:

```text
Check this repository against the "Done when" list in Documentation/DocumentationLayout.md and
report each item as met or not, with the evidence.
```

### Rules and rulebooks

Turns functions that keep growing special cases into rulebooks: the owner asks a question, small named rules answer it,
and a trace says which rule decided. Agents add behaviour beside their feature without editing the core.
Language-independent; the samples are TypeScript-like.

**Sample prompts**

Assess a project first:

```text
Read Architecture/Rulebooks.md. Do not write anything yet. Do rollout step 1 (Survey): list the
functions here that keep growing special cases, with their cases, order and default. Tell me whether
rulebooks fit (see "When not to use one"), how you would map the terms in "Adapting it", and which
decision you would convert first.
```

Rollout steps, one at a time:

```text
Following Architecture/Rulebooks.md, implement rollout step 2 only: the rule, the rulebook, the
subject base, priorities and the trace, with the engine tests listed under "The checks". Do not
convert any existing code yet.
```

```text
Continue with rollout step 3 of Rulebooks.md for <decision>. First write tests of its present
behaviour, then convert it to one rule per case with a contract, an asking method and a register
function. The same tests must pass unchanged.
```

Adding behaviour once the system is in place:

```text
Add this case as a rule, following "Working with an agent" in Architecture/Rulebooks.md: <the case>.
Tell me which rulebook it belongs to and which rules it must run before or after, then write it and
test it through the asking method. Show me the trace of one run where it decides.
```

### Event gates

Turns flows kept in scattered flags into declared graphs that a script can check and an agent can write one step at a
time. Content signals what happened; the graph decides where that leads. Language-independent; the samples are
TypeScript-like.

**Sample prompts**

Assess a project first:

```text
Read Architecture/EventGates.md. Do not write anything yet. Do rollout step 1 (Survey): list the
branching flows in this repository, where each keeps its state and what moves it. Tell me whether
event gates fit here (see "When not to use one"), how you would map the terms in "Adapting it",
and which flow you would convert first.
```

Rollout steps, one at a time:

```text
Following Architecture/EventGates.md, implement rollout step 2 only: the gate, node and transition
types, the constructor and Validate(), with a test for each row of the graph check table that
applies here. Do not write the runtime yet.
```

```text
Continue with rollout step 3 of EventGates.md: guard and effect registries, Start, Signal, Take and
the order of a move. Refusals return a result with reasons; authoring errors throw.
```

Writing a flow once the system is in place:

```text
Write a new flow with the authoring loop in Architecture/EventGates.md: <what the flow is about>.
Show me the nodes and ports first. Then do the beat pass one node at a time, the link pass, and
verify with the checks and a play test that covers each branch, a refused move and a reload.
```

### Request traces

Replaces scattered per-step logs in an existing API with one searchable event per request that says what was checked,
what failed and why. New checks are traced without logging code. The samples are C# on ASP.NET Core, with notes for
other stacks.

**Sample prompts**

Assess a project first:

```text
Read ForTheBox/RequestTraces.md. Do not write anything yet. Do rollout step 1 (Survey): list how
requests are rejected here, which logger is used and what handles exceptions. Tell me whether request
traces fit (see "When not to use one"), what you would adapt, and which endpoint you would convert first.
```

Rollout steps, one at a time:

```text
Following ForTheBox/RequestTraces.md, implement rollout step 2 only: the trace collector, the
middleware, the rule types and runner, and the registration, with the runner test. Do not convert
any endpoint yet.
```

```text
Continue with rollout step 3 of RequestTraces.md for <endpoint>. First write tests of its present
behaviour, then convert its checks. Keep the old logs for now, and ask me before changing any status
code or response body.
```

Checking the result:

```text
Check this repository against the "Done when" list in ForTheBox/RequestTraces.md and report each
item as met or not, with the evidence.
```

## Adding a workflow

Put it under a topic folder (e.g. `Documentation/`) and add a row to the table above with sample prompts. A workflow
should be portable: it says what to build and why, how to adapt it to another stack, and in what order to roll it out.
It should never contain one project's finished references.

## License

See [LICENSE](LICENSE).
