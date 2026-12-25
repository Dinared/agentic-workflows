# Rules and rulebooks

Follow this to give a project **rulebooks**: decision points that anyone can extend by adding a small named rule,
without editing the code that asks. It suits projects with many interacting special cases (games, simulations, pricing,
permissions, workflows), above all when agents write much of the code. The idea is best known from the interactive
fiction system Inform 7. Code samples are TypeScript-like; use your own language, names and paths.

## The principle

Special cases usually pile up inside one function: `if (vip && !blocked || staff)`. Every new case edits the same
lines, and whoever edits them must understand all the others first. A rulebook turns the function inside out:

> **The owner asks a question. Rules answer it. The answer is written on the subject.**

- **The owner asks.** `Library.canBorrow(member, book)` builds a subject, runs a rulebook and reads the answer. It
  knows none of the special cases.
- **Rules answer.** Each is one case: a sentence for a name, a priority, a check and an execute. A new case is a new
  rule, in the file of the feature that needs it.
- **The answer is data.** Rules write to named fields of the subject. What they return only says whether to go on.

### Why it works with agents

- **Changes are additive.** An agent adds a rule beside its feature and leaves the core, and the other cases, alone.
- **The context is small.** Writing a rule takes the subject type, the rulebook's contract and perhaps one neighbouring
  rule, not the whole decision.
- **Names are documentation.** `Members with overdue books can't borrow` can be searched for, and read in a trace.
- **"Why did that happen?" has an answer.** A trace lists every rule that was checked, ran or stopped the run, so an
  agent reads the cause instead of guessing it from the code.

### When not to use one

The cost is indirection: the full behaviour is no longer in one place. The [trace](#the-trace) and the
[catalog](#the-catalog) pay for it, so don't skip them. Keep a plain function when nobody will add a case, when it is
pure calculation, or when it sits in a hot loop. If you need rules that infer facts from one another, look at a real
inference engine; this is an ordered list, on purpose.

## The model

| Piece | What it is |
|---|---|
| Rule | a name, a priority, an optional `check` (does it apply?) and an optional `execute` (what it does) |
| Rulebook | a named set of rules for one question, run by priority, highest first |
| Subject | the object a run is about: the inputs, and the fields where rules write decisions |
| Mix | several rulebooks run as one, such as "this instance's rules" and "everyone's rules" |
| Pipeline | several rulebooks run in a fixed order, for operations with stages |
| Trace | the record of every run, check and execute |

### The one return value

`execute` returns `true` to let the next rules run, or `false` to stop the rulebook. **That is all it ever means, in
every rulebook.** It never means "allowed", "failed" or "handled".

This is the convention most worth keeping. If `false` means "refused" in one rulebook and "done" in another, every rule
has to be read together with its caller, and authors, human or not, will mix them up. If your language makes it cheap,
return a named value (`Next`, `Stop`) instead of a boolean.

| The rule | Writes | Returns |
|---|---|---|
| decides, and nothing after it matters | the decision | `false` |
| adjusts a running value | the new value | `true` |
| only reacts (logs, updates the screen) | nothing | `true` |

### A minimal version

```ts
class Rule<T> {
    // options: { name, priority, check = () => true, execute = () => true }
}

class Rulebook<T extends Subject> {
    async run(subject: T): Promise<void> {
        for (const rule of this.sortedSnapshot()) {
            if (!(await trace.check(rule, subject))) continue;
            if (!(await trace.execute(rule, subject))) return;
        }
    }
}
```

Details that matter:

- **Sort stably**, so rules with equal priority keep the order they were added in.
- **Iterate a snapshot.** A rule may add or remove rules; those changes apply from the next run.
- **Checks only read.** All changes belong in `execute`, so a check can be traced, repeated or tested freely.
- **Errors propagate.** Record the error in the trace and rethrow it. A swallowed error looks like "no rule applied".
- **A rule is fixed once made.** Changing its check or execute later makes old traces lie.
- **Type rules by the least they need.** A rule for any `Operation` should fit the rulebook of a specific one (in type
  terms, rules are contravariant in their subject).
- **Run returns nothing.** Callers read the subject, so there is no second result to misread.

### Priorities

Three named levels cover most rules: `LOW` (defaults and fallbacks), `MEDIUM` (most rules) and `HIGH` (urgent
exceptions). When a rule must run before or after *one particular* rule, derive its place from that rule:

```ts
priority: Rule.before(OverdueRule)   // OverdueRule.priority + 1
```

This records the reason for the order in code. Bare numbers start a bidding war (`100`, `101`, `999`) that nobody can
explain later. Two rules whose order matters must never share a priority. Leave gaps between the levels, and remember
that `before` only places a rule relative to the one it names: a third rule may still land between or beside them.

## Giving a decision to rules

The pattern, for a class that decides something:

1. **A subject type:** the inputs, plus optional fields for the decisions.
2. **Two rulebooks:** a shared one for every instance, and one per instance. Name them so that a trace tells them apart
   (`Any book can be borrowed`, `This book can be borrowed`).
3. **A mix of both.** Rules run by priority across the two; on a tie, the instance's own rules go first.
4. **One method that asks.** It builds the subject, runs the mix, reads the answer and applies the default. Callers use
   the method, never the rulebooks.
5. **A contract** in a doc comment on the rulebook: when it runs, which field decides, what stopping means and what
   happens when no rule decides.

```ts
class BorrowSubject extends Subject {
    allowed?: boolean;
    reason?: string;
    constructor(readonly member: Member, readonly book: Book) { super(); }
}

class Book {
    /**
     * Whether a member may borrow a book. Allowed when no rule decides.
     * @subject BorrowSubject
     * @decides subject.allowed and subject.reason
     * @stops false = a rule decided; true = let the later rules decide
     */
    static readonly CanBorrow = new Rulebook<BorrowSubject>("Any book can be borrowed");
    readonly CanBorrow = new Rulebook<BorrowSubject>("This book can be borrowed");
    private readonly canBorrowMix = new RulebookMix("Can borrow", this.CanBorrow, Book.CanBorrow);

    async canBeBorrowedBy(member: Member) {
        const subject = new BorrowSubject(member, this);
        await this.canBorrowMix.run(subject);
        return { allowed: subject.allowed ?? true, reason: subject.reason };
    }
}
```

Features then add cases without touching `Book`:

```ts
export const OverdueRule = new Rule<BorrowSubject>({
    name: "Members with overdue books can't borrow",
    priority: Priority.MEDIUM,
    check: (s) => s.member.hasOverdue(),
    execute: (s) => { s.allowed = false; s.reason = "return your overdue books first"; return false; },
});

export const StaffRule = new Rule<BorrowSubject>({
    name: "Staff can borrow even with overdue books",
    priority: Rule.before(OverdueRule),
    check: (s) => s.member.isStaff,
    execute: (s) => { s.allowed = true; return false; },
});

export function registerLoanRules() {
    Book.CanBorrow.add(OverdueRule, StaffRule);
}
```

A mix can take more layers, most specific first (instance, category, everyone). A rule in several layers runs once.
Cache the merged list and rebuild it only when one of its rulebooks changes.

**Decide the default in one place.** Either the asking method supplies it (`?? true`) or a `LOW` rule does. For
permissions and other risky questions, default to *no*: a rule that was never registered must not open a door.

### Registration

Defining a rule and adding it are separate steps. Adding rules as a side effect of importing a file makes behaviour
depend on import order, and leaves tests unable to start clean. Put them in a `register...()` function, called from one
explicit list at startup. Forgetting that call is the most common mistake with rulebooks, so have a check or a test
catch it (see [The checks](#the-checks)).

Rules that come and go (a temporary status, a plugin) keep a reference to the rule object and remove that same object.

## Pipelines for operations

"Is this allowed?" is one question. *Doing* something is several, and one rulebook for all of them forces priorities to
carry the meaning. Give operations stages, each its own rulebook mixed with a global one for every operation:

| Stage | Asks | Typical rule |
|---|---|---|
| CHECK | is it possible at all? | members with overdue books can't borrow |
| INSTEAD | should something else happen in its place? | a reserved copy starts a reservation pickup |
| BEFORE | what comes first, and can it still be interrupted? | ask to confirm a long loan |
| EXECUTE | what changes? | the book moves to the member |
| AFTER | what follows from it? | the waiting list is updated |
| REPORT | who is told, and how? | send the receipt |

- **Failing is explicit.** A stage fails only through the subject: `return subject.fail("reason")`, which records the
  reason and returns `false`. A plain `false` stops that stage's later rules and the operation goes on.
- **INSTEAD has its own fields:** the replacement operation, or a flag that stops this one. Clear them before the stage
  runs, so an old answer isn't read twice.
- **CHECK can run alone,** to grey out a button or to let an AI player choose among possible moves. So it must not
  change anything.
- **Only EXECUTE and AFTER change the world.** REPORT reads and tells, and can't fail.
- **Global rules reach every operation**, including ones written later: "a suspended member can do nothing" is one rule
  in the global CHECK.

Start with the stages you need (CHECK, EXECUTE and REPORT are a good first set), but keep the order fixed.

## Skipping and overruling

Sometimes one rule must cancel another, for one run only. Let it name the rule it cancels:

- **skip**: that rule is neither checked nor executed for the rest of the run;
- **overrule**: that rule runs, but its stop is ignored.

Keep these on the *run*, not on the rulebook, so nested or simultaneous runs don't affect each other, and record both in
the trace. Add them only when priorities can't express the case; most projects can start without them.

## The trace

Build this together with the rulebook, not later. It replaces the readability that the indirection costs.

- **A run:** id, parent run and depth (rules can run other rulebooks), rulebook name, a short description of the
  subject, the result, the duration and any error.
- **An event:** the run, rule name, priority, phase (`CHECK`, `EXECUTE`, `SKIPPED`), result and any error. A rule may
  attach a note on why it decided ("score 12, needs 15").

Record plain objects, not log strings, so they can be filtered and asserted on. Offer:

- **a query:** by rulebook, rule, phase, result, subject or time, and "only errors";
- **a readable form,** one line per event, indented by depth;
- **a JSON dump** from tests or a headless run, for an agent to filter with `jq`.

```text
Can borrow (member: Ana, book: Atlas)
  CHECK    Staff can borrow even with overdue books   no
  CHECK    Members with overdue books can't borrow    yes
  EXECUTE  Members with overdue books can't borrow    stopped
```

Bound the history and drop the oldest. The trace must never break the program: a failure while describing a subject is
swallowed, while the rule's own error is rethrown. If runs can overlap (a server, parallel jobs), carry the current run
in a context object or async-local storage: a global stack only works for one run at a time. Mind what subjects hold
before dumping traces with personal data in them.

## The catalog

Agents need to find the right rulebook before they can add a rule. Generate one page from the contracts in the doc
comments: every rulebook, its subject, the field that decides, what stopping means and its stage. If rules are
registered at startup, a second list can print each rulebook's rules in running order. Never write either by hand.

## The checks

Run them in the pre-merge command:

| Check | Fails when |
|---|---|
| contract | a rulebook lacks its subject, its deciding field or its meaning of stopping |
| catalog | the generated page is out of date |
| names | a rule has an empty name, or two different rules in one rulebook share a name |
| registration | an exported `register...()` function is never called |
| priority | a rule uses a bare number instead of a level or `before`/`after` (allow exceptions with a reason) |
| types | a rule doesn't fit its rulebook's subject (from the compiler, if there is one) |

Test at two levels. **Through the asking method**, with the real rules registered: "a staff member with overdue books
can borrow". This is what catches a missing registration and a wrong order. **On the engine itself**, once: order, ties,
stopping, a mix, nested runs, errors, and rules added during a run.

## Working with an agent

Put this in the project's agent instructions, with your own names:

```text
Behaviour is added with rules, not by editing the method that asks. To add a case:
1. Find the rulebook in the catalog and read its contract.
2. List its current rules and decide which one yours must run before or after.
3. Write the rule in your feature's file: a sentence as name, a read-only check, the decision written
   to the subject. `true` lets the next rules run, `false` stops; it never means anything else.
4. Add it in the feature's register function.
5. Test through the asking method, including one case where your rule must not apply.
If something behaves unexpectedly, read the trace of that run before reading code.
If no rulebook asks the question, propose one; don't add an `if` to the core.
```

For debugging, give the agent the trace of the run in question. The usual causes are visible in it: the rule isn't
listed (never registered, or stopped by an earlier rule), its check said no, or a later rule wrote over its decision.

## Adapting it

| Here | In your project |
|---|---|
| async `check` and `execute` | plain functions where nothing waits; one style everywhere is simpler |
| static and instance rulebooks | a registry keyed by type and by id, where classes don't suit |
| rule objects | functions with a decorator, structs with function pointers, or a trait or interface |
| doc-comment contracts | fields on the rulebook itself, which the catalog reads at run time |
| `RulebookMix` | a list of rulebooks merged by priority when asked |

In a system with a database, run EXECUTE and AFTER in one transaction, and send external messages from REPORT once it
commits.

Keep these whatever the stack: one meaning for the return value, decisions on the subject, sentence names, explicit
registration, order by relation instead of by number, and a trace.

Branching flows sit well on top: an [event gate](EventGates.md) can run its guards and effects as rules, which gives
them the same trace and lets content overrule them.

## Rollout

Each step is useful by itself.

1. **Survey.** Find the functions that keep growing special cases, and pick one decision with three or more. List its
   cases, their order and the default.
2. **The engine and the trace:** `Rule`, `Rulebook`, the subject base and priorities, with the engine tests.
3. **Convert the chosen decision.** First write tests of its present behaviour. Then one rule per case, a contract, the
   asking method and a register function. The same tests must pass.
4. **The mix,** when an instance or a category first needs its own rule.
5. **The catalog and the checks,** then the agent instructions above.
6. **The pipeline,** if the project has operations with checks, effects and reports. Convert one operation first.
7. **Convert others as they are touched.** Leave stable functions alone.

## Pitfalls

- **Returning the answer.** `return isAllowed` looks right and stops the rulebook at random. Write it to the subject.
- **Stopping out of habit.** A rule that only reacts and returns `false` silently disables every rule below it.
- **A check that changes something.** It runs even when the rule turns out not to apply.
- **One subject for many questions.** Fields pile up and nobody knows which rulebook sets them. One question, one
  subject type, and a new subject each time it is asked (the stages of one operation share theirs).
- **A rule with an `if` inside.** Two cases in one `execute` can't be ordered, overruled or traced separately. Split it.
- **Calling the rulebook directly.** The caller skips the default and the mix. Go through the asking method.
- **Relying on ties.** The order holds until someone changes the registration list. Use `before` or `after`.
- **Vague names.** `Borrow rule 2` makes the trace useless. Say who, what and when.
- **Rulebooks everywhere.** Every one is a promise that others may change that decision. Make the promise where it
  helps.

## Done when

- One real decision with several cases runs through a rulebook, and its old branches are gone.
- A new case can be added in its own feature's file, with no edit to the code that asks.
- Every rulebook has a contract, and the catalog is generated from them and checked.
- No rule returns a decision; callers get the answer from the asking method, never from the rulebook.
- The trace of a run answers "why did this happen?" without opening the code.
- The checks run in the pre-merge command, and the agent instructions say how to add a rule.
