# Event gates

Follow this to give a project **event gates**: branching flows (quests, scripted scenes, onboarding, multi-step
requests) declared as a graph of steps, so the engine, a check and an author can all tell where a flow is, what can
happen next and why everything else is ruled out. It suits flows that people or agents write often and that must
survive a save and reload. Code samples are TypeScript-like; use your own language, names and paths.

## The principle

A flow kept in scattered flags (`if (talkedToKeeper && !hasLedger)`) can't be checked, drawn or handed to an agent: its
shape exists only in the control flow of many files. An event gate splits it in three:

> **The graph is data, the behaviour is named, and content only signals.**

- **The graph is data.** Nodes and transitions are plain objects, so a script can validate, export and draw them.
- **The behaviour is named.** A condition or a consequence is a call of a registered function with a name, a
  description and typed arguments, never an inline closure. A closure can't be exported, described or listed.
- **Content only signals.** A dialogue, an event handler or a button says *what happened* ("accept"). The graph alone
  decides where that leads, so a step can be written without knowing the steps around it.

The last point is what makes gates work for agents: one step fits in a small prompt, and linking the steps is a
separate, checkable task.

**When not to use one.** A linear flow with no branches, or a single flag, doesn't need a gate. If the flow needs
parallel branches, timers or work spread over several machines, look at a statechart library or a workflow engine
first: a gate is at one node at a time, in one process.

## The model

| Piece | What it is |
|---|---|
| Gate | a fixed id, a unique name, an entry node, nodes and transitions |
| Node | one step of the flow: a **beat**, which has ways out, or a **terminal**, which ends the flow with an outcome |
| Port | a named way out of a node (`accept`, `refuse`): what content signals |
| Transition | a link from one node's port to another node, with guards and effects |
| Guard | a named condition: may this transition be taken now? Reads only |
| Effect | a named consequence of a move: gives an item, sends a message, changes a record |
| Owner | what the flow belongs to (a quest, a scene, a request); it holds the saved state |

### Node

| Field | Meaning |
|---|---|
| `id` | fixed; it is in saved data |
| `kind`, `outcome` | `beat`, or `terminal` with an outcome (`complete`, `fail`) |
| `title`, `summary` | for authors and tools: a label, and one sentence on what the step is for |
| `objective` | the text users see while the flow is here, or an explicit `null` |
| `content` | the dialogue, form or script of this step, and who runs it (below) |
| `exits` | the ports it can signal |
| `onEnter`, `onExit` | effects |

`content.runs` is `"on-enter"` (the gate runs it on entering the node) or `"by-content"` (something else runs it, such
as clicking a character, and the gate only names it). Say which: content run by both sides runs twice.

### Transition

| Field | Meaning |
|---|---|
| `id` | fixed; it is in the saved history |
| `from`, `fromPort`, `to` | the link |
| `label` | wording for tools and authors, not for users |
| `guards` | all must pass; none means always open |
| `effects` | run when it is taken |
| `once` | it can be taken only once |

Declaring ports on the node *and* on the transition looks redundant. It is the point: the two are written at different
times, perhaps by different authors, and a check compares them.

### Example

```text
ask-keeper ──accept──▶ search ──found──▶ ledger-returned (complete)
    │                  │    ▲
    │                 ask  back
    │                  ▼    │
    │                 ask-porter   (side step: a hint, then back)
    └──refuse──▶ keeper-refused (fail)
```

```ts
const gate = new EventGate("<uuid>", {
    name: "The missing ledger",
    entry: "ask-keeper",
    nodes: [
        { id: "ask-keeper", kind: "beat", title: "The keeper asks for help", summary: "The keeper lost a ledger.",
          objective: "Talk to the keeper.", content: { code: talkKeeper, runs: "by-content" }, exits: ["accept", "refuse"] },
        { id: "search", kind: "beat", title: "Search the house", summary: "The ledger is in the cellar.",
          objective: "Find the ledger.", content: { code: talkKeeper, runs: "by-content" }, exits: ["found", "ask"] },
        { id: "ask-porter", kind: "beat", title: "Ask the porter", summary: "Optional: the porter saw it.",
          objective: null, content: { code: porterHint, runs: "on-enter" }, exits: ["back"] },
        { id: "ledger-returned", kind: "terminal", outcome: "complete", title: "Ledger returned",
          summary: "The keeper has it back.", objective: null },
        { id: "keeper-refused", kind: "terminal", outcome: "fail", title: "Refused",
          summary: "The player said no.", objective: null },
    ],
    transitions: [
        { id: "accept", from: "ask-keeper", fromPort: "accept", to: "search", label: "Agree to help" },
        { id: "refuse", from: "ask-keeper", fromPort: "refuse", to: "keeper-refused", label: "Refuse" },
        { id: "ask", from: "search", fromPort: "ask", to: "ask-porter", label: "Ask the porter for a hint",
          guards: [ItemStillIn({ item: ledger, place: cellar })] },
        { id: "back", from: "ask-porter", fromPort: "back", to: "search", label: "Resume searching" },
        { id: "found", from: "search", fromPort: "found", to: "ledger-returned", label: "Return the ledger",
          guards: [PlayerHolds({ item: ledger }), IsPresent({ person: keeper })],
          effects: [GiveItem({ item: ledger, to: keeper })] },
    ],
});
const quest = new Quest("<uuid>", { name: "The missing ledger", gate });
```

The keeper's dialogue ends with `await gate.Signal("accept")`. It doesn't know that `search` exists.

## Guards and effects

Define each once, in a registry, and get back a typed factory. The gate holds *calls* of factories.

```ts
export const PlayerHolds = Guard.define({
    name: "player.holds",
    description: "The player holds {item}",
    args: { item: Item },
    decide: (g, { item }) => player.has(item) || g.Refuse(`the player doesn't hold ${item.name}`),
});

export const GiveItem = Effect.define({
    name: "item.give",
    description: "Give {item} to {to}",
    args: { item: Item, to: Person },
    run: (_, { item, to }) => to.receive(item),
});
```

- **Names are unique**, and defining one twice throws. A name is how exports, traces and prompts refer to it.
- **The argument spec does two jobs:** it types the call at compile time, and it is checked when the call is made, so
  a wrong argument fails where the gate is written and not when a user reaches that step.
- **The description is a template** filled with the call's arguments, for tools and as the default refusal reason.
- **A refusal has a reason**, written for the author: `the player doesn't hold the ledger`, not `false`. This is most
  of the debugging value of the system.
- **Guards read, effects write.** Guards also run when a tool only asks what is open, so a guard with a side effect
  fires at random moments.
- **Shared and one-off definitions live apart:** a shared registry file, and a `<flow>.guards` file beside the flow
  that needs a special one. Never in the gate file.

If the project has a rule engine (see [Rules and rulebooks](Rulebooks.md)), event bus or middleware chain, run guards
and effects through it as named entries. You get its tracing, and content can overrule a guard in one case without
editing it. Otherwise call the function directly and log the decision. Either way, a guard nobody decided or an effect
nobody ran is an error, never a pass.

## The runtime

| Method | Does |
|---|---|
| `Start()` | starts the owner at the entry node and enters it |
| `Signal(port)` | takes the one open transition on that port of the current node |
| `Take(transitionId)` | takes one transition by id, for tools and special cases |
| `GetCurrent`, `IsAt`, `GetVisited`, `GetTaken` | where it is and has been |
| `GetAvailable`, `GetEliminated` | the transitions from here that are open, and those that are shut with the reason |
| `Describe()` | all of the above as JSON, for authors, agents and tests |
| `Export()` | the whole graph as JSON, guards and effects by name, arguments and description |
| `Validate()` | the graph's problems (see [The checks](#the-checks)) |

### The order of a move

1. The owner is active, and the gate is at the transition's `from` node.
2. A `once` transition hasn't been taken.
3. The guards pass, in order. The first refusal stops and gives the reason.
4. The owner agrees to the change, if it has rules of its own.
5. **The state changes:** the current node, the visited list and the taken list.
6. `onExit` of the old node, then the transition's effects, then `onEnter` of the new node.
7. The new node's `on-enter` content.

Effects run after the state changes, so an effect that reads the gate sees where the flow is now. The cost: if an
effect throws, the flow has already moved. In memory, treat that as a bug and report it loudly. With a database, put
steps 5 and 6 in one transaction, and send external side effects (emails, payments) from an outbox after it commits.

On-enter content runs last because it may signal a port itself, as the porter's hint does. That starts a second move
inside the first, which is safe only when nothing of the first is left to run. For the same reason **effects must not
signal**.

### Refusals and errors

Keep these two apart; mixing them hides bugs or crashes ordinary use.

**A refusal is ordinary use.** The user returned without the ledger. `Signal` returns
`{ moved: false, from, refused: [{ id, reason }] }`, and the content decides what to say.

**An authoring error throws**, naming the gate and the node, port or transition:

- the current node doesn't declare the signalled port;
- two transitions are open on one port at once: never pick the first silently;
- the entered beat has only `once` transitions out, all already taken;
- a guard nobody decided, or an effect nobody ran;
- somebody moved the owner around its gate.

## The owner and saved state

The gate holds no saved state. The owner does, and it is small:

```json
{ "status": "active", "current": "search", "visited": ["ask-keeper", "search"], "taken": ["accept"] }
```

- **Save ids only,** never node objects, labels or text. The graph comes from code on every load.
- **Node and transition ids are permanent** once something has been saved with them. Titles, labels and objectives can
  change freely. If a released id must go, migrate the saved data, and decide what loading an unknown node id does.
- **Don't save "what is open".** Guards depend on the world, so a shut transition can open again. Ask each time.
- **Only the gate moves the owner.** The gate raises a flag while it moves; the owner's own `start` and `advance` throw
  without it. Otherwise a shortcut elsewhere skips the guards and effects, and the history lies.
- **Keep the owner an interface** (status, current node, histories, `start`, `advance`). Then several kinds of flow
  share one gate implementation: a quest *waits* for users to signal its ports by acting, while a scripted scene
  *drives* itself, offering the open ports of each step as choices.

If two requests can signal one gate at the same time (a server), serialize the moves per owner with a lock or a version
column. The rules above assume one move at a time, apart from on-enter content.

## The checks

Run them all in the project's pre-merge command. Each error names the gate and the node, port or transition, so an
agent can repair one piece without reading the whole flow.

**Graph check** (`Validate()` on every gate). Report every problem at once instead of throwing at the first:

| Check | Fails when |
|---|---|
| ids | a node or transition id is empty or repeated |
| references | the entry, or a transition's `from` or `to`, isn't a node |
| ports | a transition starts from an undeclared port, or a port has no transition |
| terminals | a terminal has no outcome or has exits; a beat has an outcome; there is no terminal |
| dead end | a beat has no transition out |
| reachable | a node can't be reached from the entry |
| trapped | no terminal can be reached from a beat |
| owner | nothing owns the gate |
| content | a node names content that isn't registered |

This proves the *shape* only. It ignores guards, so it can't tell that a guard never passes or that two are open
together: play tests cover that.

**Source check.** In gate files, reject functions inside the gate's options (allow `objective` if its text is computed)
and reject guard or effect definitions. Use a lint rule or a small AST script. One inline closure is
enough for the export to stop being the whole truth.

**Export check.** Write every gate's `Export()` to a committed, generated file, and fail when it is out of date. A
review then shows flow changes as data, and a flowchart (e.g. Mermaid) can be rendered from it on demand.

**Play tests.** Drive the real flow with a script and assert on `Describe()`. For each gate cover every branch to its
terminal, one refused move with its reason, and a save and reload halfway.

## Authoring with an agent

Work on one step at a time; never hand over the whole flow.

1. **Beat pass.** Write one node and its content. Context: the step's purpose, the people or data in it and the port
   names wanted. It signals its ports and links to nothing.
2. **Link pass.** Write the gate file: nodes, entry and transitions. Context: the node list with ports, the intended
   links, and the list of available guards and effects with their descriptions. It doesn't touch the content. A missing
   guard is added to the flow's guards file as its own small step.
3. **Verify.** Run the checks and a play script with a reload. Read `Describe()` and the check output, not the story.
4. **Repair.** Regenerate only the beat or link the error names.

`Describe()` at the node in question is the prompt payload:

```json
{
  "gate": "The missing ledger",
  "status": "active",
  "current": "search",
  "summary": "The ledger is in the cellar.",
  "objective": "Find the ledger.",
  "available": [
    { "id": "ask", "port": "ask", "label": "Ask the porter for a hint", "to": "ask-porter" }
  ],
  "eliminated": [
    { "id": "found", "port": "found", "label": "Return the ledger", "to": "ledger-returned",
      "reason": "the player doesn't hold the ledger" }
  ],
  "visited": ["ask-keeper", "search"],
  "taken": ["accept"],
  "terminals": [{ "id": "ledger-returned", "outcome": "complete" }, { "id": "keeper-refused", "outcome": "fail" }]
}
```

A link-pass prompt:

```text
Write <flow>.gate. Nodes: <ids, kinds, titles, summaries, objectives, content, exits>.
Ports to link: <node.port → target>. Use only these guards: <name(args): description>; and these
effects: <name(args): description>. No inline functions. Every port has a transition, and every
beat reaches a terminal. If a guard you need is missing, stop and name it; don't write it here.
```

## Adapting it

| Here | In your project |
|---|---|
| quest, scene | whatever a flow belongs to: an onboarding, a support case, an approval |
| dialogue | a form, a screen, a message template, a script |
| `Signal` from a dialogue | `Signal` from a button, a webhook or a domain event |
| typed argument specs | generics, a schema library, or runtime checks in a dynamic language |
| gate files in code | JSON or YAML, if authors don't write code: guards and effects become `{ name, args }`, resolved in the registry on load |
| content check | a unit test that validates every registered gate |

Keep these whatever the stack: ports between content and graph, named guards with reasons, refusals apart from errors,
permanent ids, and a graph check before merge.

## Rollout

Each step is useful by itself and leaves the checks green.

1. **Survey.** List the existing flows, where their state lives and what moves them. Pick one small flow with a branch.
2. **Model and `Validate()`.** The types, the constructor and the graph check, with a test per failing case.
3. **Guards, effects and the runtime.** The two registries, `Start`, `Signal`, `Take` and the order of a move. Test a
   refusal, an ambiguous port, an undeclared port and on-enter content that signals.
4. **The owner.** Connect it to the existing flow object, save its state, and make it refuse moves around the gate.
5. **Convert the chosen flow** as the sample, and delete its old flags. Add its play test, with a reload.
6. **`Describe()`, `Export()`,** the source check and the export check.
7. **Write the project's guides:** one for how the system works, one for authoring a flow with the loop above, both
   pointing at the sample. Then convert other flows as they are touched, not all at once.

## Pitfalls

- **Signalling destinations.** A port named `go-to-search` puts the graph back in the content. Name what happened.
- **A flag beside the gate.** "Is this step done?" is `IsAt` or `GetVisited`. A second flag will disagree one day.
- **The least telling guard first.** Only the first refusal is reported, so put the most informative one first.
- **Trusting a move's `to` after on-enter content.** That content may have moved the gate again; read `GetCurrent()`.
- **Starting the gate from its entry content.** If a dialogue calls `Start()`, the entry node must be `by-content`, or
  the dialogue runs twice.
- **Ignoring the result of `Signal`.** It may have been refused. Check `moved` before the content says it worked.
- **One guard per flow.** Look in the shared registry first; near-identical guards make the link pass guess.

## Done when

- One real flow runs entirely through a gate, and its old flags are gone.
- Every gate passes the graph check, and a gate file with an inline function fails the source check.
- Every refusal gives a reason a person can act on, and every authoring error names the gate and the place.
- A reload halfway through a flow keeps the current node and both histories.
- Moving an owner around its gate throws.
- The exported graphs are committed and checked, and the pre-merge command runs all of it.
- An agent can add a step from the project's authoring guide and `Describe()` alone.
