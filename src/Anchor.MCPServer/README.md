# Anchor.MCPServer

This project provides an MCP server for agents to write and check TLA+ specs based on Dogwood policy sets.

```bash
anchor server                               # MCP server over stdio
anchor server --http --port 8080            # Use HTTP transport
anchor server --project-dir ./policies      # Set the project dir

anchor check policy.dw --property claim.tla # Runs the check from the CLI
```


## MCP Tools

| tool | answers | cost |
|---|---|---|
| `CheckPolicy` | is each rule load-bearing: VACUOUS, REDUNDANT, DEAD or live. `against` for a diff with a 2nd file. `property` to use a property module. | seconds to minutes (TLC once per rule) |
| `DescribePolicyModule` | what a `property` module may name for this policy, plus a skeleton that already runs | well under a second (parses only) |
| `CheckPropertyModule` | does a property module **compile** against this policy's generated vocabulary: SANY's own message, with line and column, and no model checking | about a second (one SANY parse) |
| `ExplainPropertyModule` | in English, what each claim in a property module **forbids**, which states it is checked in, whether it is `vacuous`, and which claims the `.cfg` never names | milliseconds (reads the module, runs nothing) |
| `EvaluateExpression` | the **value** of a TLA+ expression in the policy's semantics, with a property module's definitions in scope if given: `Session(960)`, `TradeAllowed(960)` | seconds (one TLC evaluation, no model check) |
| `CheckDecisionTable` | does the policy decide each session in a table the way the table says: every decision, from Anchor's model and the Dogwood engine, with the rules that decided it | seconds (one TLC evaluation, one `dogwood replay` per row) |
| `ListKnowledge` / `ReadKnowledge` | the reference articles below | in-process |

`CheckPolicy`'s `smoke` argument runs TLC as a random walk instead of exhaustively, for a model too
big to exhaust. Its results read differently and the tool description says so at length: `live` is
sound, `unknown` is **not a finding**, and a smoke run can never report VACUOUS, REDUNDANT or DEAD.
`PolicyCheckResult.Unsettled` carries the unknowns, and `Inert` deliberately excludes them -- an
agent that folded the two together would recommend deleting a working rule. See
[`checker`](../checker) for the reasoning.

The three property-module tools are the order an author works in: `CheckPropertyModule` says whether
it compiles; `ExplainPropertyModule` whether it says what was meant, which nothing else here
verifies; `EvaluateExpression` what a value actually is, when a claim fails for a reason nobody
expected. Each costs seconds or less, against the minutes a `CheckPolicy` run spends finding the
same thing out. A compile that passes says nothing about the policy, and a value is not a verdict;
the tool descriptions say so to the model.

`DescribePolicyModule` exists because `CheckPolicy`'s `property` argument asks an author to write
TLA+ against a module we GENERATE, whose vocabulary comes from that policy's own text. It cannot be
guessed, and a guess that parses is worse than one that does not: name a field the policy never
reads and the claim ranges over nothing and PASSES, reporting success having examined nothing.

`CheckDecisionTable` is the way to check a policy against what somebody meant without anyone writing
TLA+. A table is a session and the ALLOW or DENY it should get; a compliance team can write one, and
AWS's own temporal-policy posts print them. The tool holds the policy to every row through Anchor's
model and the engine, and reports a decision where the two disagree **with each other** separately,
as a defect in Anchor rather than a finding about the policy. The checker is
[`src/checker/table.py`](../checker/table.py), and
[`decision-tables`](knowledge/decision-tables.md) is the format.

The skeleton is not a stub with holes. It elaborates and checks something, because the wiring —
`EXTENDS`, the `DogwoodSemantics` instantiation, the shape of `Decide`'s arguments — is exactly the
part nobody can guess, and a skeleton that does not run teaches nothing about whether it is right.
Its claim is deliberately wrong so that running it produces a violation naming a real request.

The descriptions are written for the model that reads them rather than as API docs. Three things
they carry deliberately, because a verdict repeated without them is more confident than it deserves:

- **the bound is real** — VACUOUS means "no session of up to `attempts` attempts", not "never";
- **pass `eventSchema` whenever one exists** — without it every answer uses Dogwood's own default,
  `callerPrincipal` pinned, which is right only for a deployment that keeps it (`pinned: false` for
  one whose schema has no universal pin);
- **a refusal is not a pass** — a policy outside the modelled subset comes back with `Answered`
  false and a reason, which is a different thing from a policy with no findings.

## The knowledge base

Seven articles in [`knowledge/`](knowledge) served both by the knowledge tools and as MCP resources at `anchor://knowledge/<name>`

| article | for |
|---|---|
| `reading-verdicts` | what each verdict means, and what it does not |
| `event-schemas-and-pins` | why a `.dwschema` changes what a policy MEANS |
| `the-modelled-subset` | what gets REFUSED, and why refusing beats approximating |
| `writing-a-property-module` | stating intent, and the no-`Inputs` trap |
| `decision-tables` | checking a policy against what was meant without writing TLA+: the format, and where a table must come from |
| `smoke-vs-exhaustive` | the inverted polarity |
| `what-anchor-does-not-check` | the limits to state alongside a verdict |


## Notes
* The `check` anchor CLI verb runs the same code as the `CheckPolicy` tool so the CLI and the MCP tool
cannot answer differently.

* HTTP binds `0.0.0.0`, not the loopback.

* The translator and checker Python tools run out of process.

* Every path-bearing parameter goes through `ProjectPath.Resolve` against `--project-dir`. 
