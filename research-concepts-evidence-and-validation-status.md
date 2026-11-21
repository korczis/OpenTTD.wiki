# Evidence and validation status

A claim about a change or an experiment carries the command that supports it and that command's
result. The result has one of five names, and the naming is fail-closed: when in doubt, the
weaker name applies. A check that did not run is reported as not run, never as passed.

## In the game

The same discipline applies to data, not only to validation. The
[real-world scenario](research-mechanisms-real-world-scenario) labels every game entity it makes from a
real place OBSERVED, DERIVED, INFERRED or HYPOTHETICAL, with its evidence, rule and confidence, and
refuses an ambiguous place rather than guess. The validation statuses below say what ran; those
classes say what is known.

**The taxonomy** is defined in [`research/README.md`](research-README), "Recording an experiment":

| Status | Meaning |
|---|---|
| PASS | every validation command that ran succeeded, and the stated goal was met |
| FAIL | a required command failed, or the goal was not met |
| PARTIAL | some validation ran and passed, but coverage was incomplete or the goal only partly met |
| NOT RUN | validation was not executed |
| NOT APPLICABLE | the change has no meaningful validation command |

**The rule**
[`never-report-unrun-validation-as-pass.v1.md`](ai-repo-rules-project-never-report-unrun-validation-as-pass-v1)
is blocking: name the tier and its exit status, never present a debug or instrumented result as
release behaviour, and withdraw a claim that has no command behind it.

**The gate** ([mechanism: validation gate](research-mechanisms-validation-gate)) follows the same
taxonomy in its exit codes. [`tools/gate.sh`](https://github.com/korczis/OpenTTD/blob/4ec34e8edd5add107e84faf816a7a900d074d9d8/tools/gate.sh) has the tiers `smoke`,
`change`, `research` and `full`. When the regression cases cannot run because no base graphics set
is found, the tier reports them as NOT RUN and exits 3 (PARTIAL), not 0
([`research/baseset-prerequisite-macos.md`](research-baseset-prerequisite-macos)).

**In the engine.** Each MCP decision ends with a verdict that keeps "the command ran" apart from
"the effect was observed": `VERIFIED_SUCCESS`, `VERIFIED_FAILURE` or `EXECUTED_UNVERIFIED`
(`src/prismatic_mcp/prismatic_mcp_server.cpp`; see [Human in the loop](research-concepts-human-in-the-loop)).

**For measurements of the bot.** The advisory rule
[`a-tuning-claim-needs-held-start-pairs.v1.md`](ai-repo-rules-project-a-tuning-claim-needs-held-start-pairs-v1)
says a default of the bot or the planner changes on a measurement only when paired duels, started
from a held game, on three seeds favour it beyond the rival's spread. It exists because of a
recorded mistake: a +10.4% result for one setting turned out to be noise, and a re-measure with
the held start gave -1.0%
([`research/results/duel-20261117T234725-seed31337.md`](research-results-duel-20261117T234725-seed31337),
knowledge
[`duels-run-side-by-side-are-noisy.md`](ai-repo-knowledge-curated-duels-run-side-by-side-are-noisy)).
A result short of that is reported as inconclusive. See also
[mechanism: duels](research-mechanisms-duels).

**Examples of honest status in the fork's own records:**

- [`research/prismatic-mcp/determinism-ab.md`](research-prismatic-mcp-determinism-ab) reports PASS
  and states that the comparison is per game day, not per tick.
- [`research/rail-steward.md`](research-rail-steward), "What was checked", reports one 12-month duel
  and says that it is one run and that the A/B against the previous geometry is still to run.
- The knowledge note
  [`the-planner-overpredicts-what-a-line-earns.md`](ai-repo-knowledge-curated-the-planner-overpredicts-what-a-line-earns)
  records that an early A/B of calibration ran with a defect found by an independent review, and
  that its result therefore says nothing about a correct calibration.

## In the real world

- **Audit and assurance.** An auditor's working papers record what was tested, on what sample,
  and with what result. "Not tested" is a valid and necessary entry.
- **Release engineering.** A release note that says "tests pass" when the integration suite was
  skipped is the failure this taxonomy prevents.
- **Investigation reports.** A finding is labelled by how it is known: observed in a source,
  derived from observed facts, or inferred. A reader can then weigh it.
- **Agent reports.** An agent summarising its own work tends to round up. A fixed vocabulary and
  a rule that every claim names its command make the rounding visible.

What the game lets you test: whether an agent reports what it ran when the honest answer is
inconvenient. In this fork a full build and test run is long and a duel takes wall-clock minutes
per game month, so there is a real temptation to skip and claim.

## A picture

```mermaid
flowchart TD
    claim["A claim about a change"] --> ran{"Did the validation<br/>command run?"}
    ran -- "no" --> na{"Is there a meaningful<br/>command at all?"}
    na -- "no" --> NA["NOT APPLICABLE"]
    na -- "yes" --> NR["NOT RUN"]
    ran -- "yes" --> ok{"Did every command<br/>that ran succeed?"}
    ok -- "no" --> F["FAIL"]
    ok -- "yes" --> full{"Was coverage complete<br/>and the goal met?"}
    full -- "partly" --> P["PARTIAL"]
    full -- "yes" --> PASS["PASS"]
    full -- "unsure" --> P
```

## Limits

- The taxonomy depends on the reporter knowing what "complete coverage" means for the change. A
  wrong idea of coverage still produces a confident PASS.
- The held-start rule is advisory and enforced by review, not by a tool: no gate runs a duel.
- A game measurement is a measurement of the game. A result on three seeds says little about a
  fourth map, and nothing about the real world.

## Related

- [Calibration against reality](research-concepts-calibration-against-reality): the measurement that this rule
  most often applies to.
- [End to end, or it does not exist](research-concepts-end-to-end-or-it-does-not-exist): a page counts only when
  a check ran against it.
- [Digital twin testbed](research-concepts-digital-twin-testbed): duels as experiments with a stated result.
- [Derived, not restated](research-concepts-derived-not-restated): status is derived from what ran.

---

**Linked from 17 document(s):** [Agents and supervision](research-concepts-agents-and-supervision) · [Calibration against reality](research-concepts-calibration-against-reality) · [Concepts: what the fork demonstrates](research-concepts-README) · [Derived, not restated](research-concepts-derived-not-restated) · [Deterministic lockstep](research-concepts-deterministic-lockstep) · [Digital twin testbed](research-concepts-digital-twin-testbed) · [Duels](research-mechanisms-duels) · [End to end, or it does not exist](research-concepts-end-to-end-or-it-does-not-exist) · [Event bus and store](research-mechanisms-event-bus-and-store) · [Human in the loop](research-concepts-human-in-the-loop) · [Majordomus supervision](research-mechanisms-majordomus-supervision) · [OpenTTD · LLM & agent lab](Home) · [Portfolio under a budget](research-concepts-portfolio-under-a-budget) · [Published surfaces](research-mechanisms-published-surfaces) · [Real-world scenario](research-mechanisms-real-world-scenario) · [Research / validation layer](research-README) · [Validation gate](research-mechanisms-validation-gate)
