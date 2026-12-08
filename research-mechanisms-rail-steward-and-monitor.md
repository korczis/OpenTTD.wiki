# Rail steward and monitor

**RESEARCH-ONLY.** Two Rhai scripts that look after the owner's railway once PrismaticAI has built
it. The steward decides, per line, how many trains and wagons it should run, or whether it should
close, and hands each decision to the bot as a setting. The monitor reports what is wrong (crashed,
lost, unserved, broken-down, stopped or old trains, and the bot's rail warnings) to the Majordomus
board. Both run as services from the panel's Scripts page. The deep explanation is
[`research/rail-steward.md`](research-rail-steward); this page is the short mechanism view.

## Why it exists

A line that is built and then left alone either runs short of trains while cargo piles up, or keeps
paying maintenance on trains that lose money. The bot alone cannot judge that well from inside one
heartbeat. A steward outside the game reads the whole picture, decides, and lets the bot carry the
change out. Its real-world counterpart is a capacity planner beside an operations team: it sets
targets, operations reconcile to them, and a separate monitor raises alarms.

## How it works

```mermaid
sequenceDiagram
  participant B as PrismaticAI
  participant P as Control panel
  participant S as rail_steward.rhai
  participant M as rail_monitor.rhai
  participant O as Owner
  participant K as Majordomus board
  B->>P: line record in ai.log, at build and every month
  S->>P: read records, vehicles, stations, engines, waiting cargo in test mode
  S->>S: decide close, lengthen, add, shrink, then choose within the cash
  S->>P: openttd.ai.set_setting line N trains or wagons
  P-->>O: pending approval
  O->>P: approve
  P->>B: setting changed
  B->>B: ReconcileLines on the next heartbeat
  M->>P: read vehicles and records every round
  M->>K: board_post openttd instance rail
```

- **Read** (`rail_lib.rhai`). Line records joined with `openttd://vehicles`, `openttd://stations`
  and `openttd://engines`; waiting cargo through the Script API in test mode, which changes
  nothing.
- **Decide and choose.** Close a line that lost money two years running; lengthen trains while a
  trainload waits; add a train when trains are full length; shrink when little waits. Closing and
  shrinking are always chosen; the rest goes through AlgoGlyph `knapsack-dp` over the cash above
  the reserve, or a greedy choice without AlgoGlyph, and the answer names the solver.
- **Hand over.** Each target is a bot setting, so it passes the [approval gate](research-mechanisms-approval-gate)
  unless the owner switched auto-approve on. `STEWARD_DRY=1` decides and prints only.
- **Renew.** A faster buildable locomotive on the same rails is handed to the game's own
  autoreplace through the Script API.
- **Monitor.** Every `MONITOR_EVERY_S` it ranks problems worst first and posts the named claim
  `openttd:<instance>:rail` when the report changes. `MCP_BOARD_DRY=1` prints instead.
- **Advice** (`advice_lib.rhai`). Every `ADVICE_EVERY_S` the monitor also reads the game's advice
  news (`news.shown` events with `advice`), groups them by advice and vehicle and joins each with
  the vehicle's line. It keeps a tally per company on the shared blackboard (`advice.<company>`),
  writes a mesh `observation`, and says one chat line for the owner's company when an advice is
  new and still holds. It issues no game command and approves nothing
  ([The game's advice](research-rail-steward#the-games-advice)).

## Where it lives

| File | What it holds |
|---|---|
| [`tools/research/mcp-panel/rhai/rail_lib.rhai`](https://github.com/korczis/OpenTTD/blob/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/tools/research/mcp-panel/rhai/rail_lib.rhai) | pure functions: records, lines, targets, choices, renewals, problems |
| [`tools/research/mcp-panel/rhai/rail_steward.rhai`](https://github.com/korczis/OpenTTD/blob/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/tools/research/mcp-panel/rhai/rail_steward.rhai) | the steward's round |
| [`tools/research/mcp-panel/rhai/rail_monitor.rhai`](https://github.com/korczis/OpenTTD/blob/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/tools/research/mcp-panel/rhai/rail_monitor.rhai) | the monitor's round and its look at the advice |
| [`tools/research/mcp-panel/rhai/advice_lib.rhai`](https://github.com/korczis/OpenTTD/blob/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/tools/research/mcp-panel/rhai/advice_lib.rhai) | pure functions: advice items, groups, the vehicle's line, the tally, the chat line |
| [`tools/research/prismatic-ai/PrismaticAI/lines.nut`](https://github.com/korczis/OpenTTD/blob/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/tools/research/prismatic-ai/PrismaticAI/lines.nut) | the bot side: records and `ReconcileLines` |
| [`tools/research/mcp-rhai/src/board.rs`](https://github.com/korczis/OpenTTD/blob/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/tools/research/mcp-rhai/src/board.rs) | the board client behind `board_post` |
| [`tools/research/mcp-rhai/src/panel_scripts.rs`](https://github.com/korczis/OpenTTD/blob/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/tools/research/mcp-rhai/src/panel_scripts.rs) | services and hot reload |

## How it is tested

- `cargo test` in `tools/research/mcp-rhai`: the `rail_*` tests in `main.rs` run `rail_lib.rhai` on
  fixtures (records, targets, choices within a budget, renewals, the monitor's ranking); the
  `advice_*` tests run `advice_lib.rhai` on advice events (grouping, the line, what still holds,
  the tally, who hears it).
- `tools/research/mcp-scripts-check` drives the Scripts page that runs them.
- Duels on seed 4242 with the new geometry and with line targets are recorded in
  [`research/results/`](https://github.com/korczis/OpenTTD/tree/aaf7d89093b6a76c447ed8f6d87b4b62934889b5/research/results) and read in [`../rail-steward.md`](research-rail-steward)
  ("What was checked"), which also says what is still to run: a held-start A/B against the earlier
  geometry.

## Related

- [PrismaticAI](research-mechanisms-prismatic-ai), [Rhai scripting](research-mechanisms-rhai-scripting),
  [Approval gate](research-mechanisms-approval-gate), [Majordomus supervision](research-mechanisms-majordomus-supervision),
  [Planner and AlgoGlyph](research-mechanisms-planner-and-algoglyph)
- [Desired-state reconciliation](research-concepts-desired-state-reconciliation),
  [Portfolio under a budget](research-concepts-portfolio-under-a-budget),
  [Human in the loop](research-concepts-human-in-the-loop)

---

**Linked from 11 document(s):** [Agents and supervision](research-concepts-agents-and-supervision) · [Analysis 2026-11-23: why PrismaticAI loses to AAAHogEx, and why nothing reacted](research-analysis-2026-11-23-why-prismatic-loses) · [Approval gate](research-mechanisms-approval-gate) · [Desired-state reconciliation](research-concepts-desired-state-reconciliation) · [Majordomus supervision](research-mechanisms-majordomus-supervision) · [Mechanisms](research-mechanisms-README) · [Planner and AlgoGlyph](research-mechanisms-planner-and-algoglyph) · [PrismaticAI](research-mechanisms-prismatic-ai) · [README](Home) · [Research / validation layer](research-README) · [Rhai scripting](research-mechanisms-rhai-scripting)
