# PrismaticAI

**RESEARCH-ONLY.** PrismaticAI is the owner's company AI: a Squirrel script that OpenTTD loads like
any AI from BaNaNaS and that plays one company. It builds bus routes, intercity roads, airports,
freight rail and passenger rail. What it builds first comes from its settings, which the control
panel fills from the planner's portfolio. Its rail lines are kept as desired state that an outside
steward sets and the bot reconciles. It is content, not engine code: no CMake option builds or
ships it, and it stays out of the `bin/ai/` folder upstream ships.

## Why it exists

The planner decides; something in the game has to carry the decision out with the game's own
rules. An AI script is the game's supported way to act as a company: it issues the same commands a
player issues, through the Script API, so it needs no special access and stays deterministic. Its
settings are the steering wheel from outside, and because they are `CONFIG_INGAME`, a change
reaches a running bot through `openttd.ai.set_setting`, which waits for the owner's approval. The
real-world counterpart is an execution agent under a planning system: the planner sets targets, the
agent executes them on the ground and reports back.

## How it works

```mermaid
flowchart TB
  SET["Settings, info.nut<br/>rail_a, fr_*, air_*, own_lines, line N targets"] --> HB["Heartbeat loop, main.nut"]
  HB --> AIR["Planner's air pair, air.nut"]
  HB --> FR["Planner's freight and passenger rail, rail.nut"]
  HB --> OWN["Own lines and buses<br/>roadstop.nut, intercity.nut"]
  HB --> FL["Fleet follows demand, fleet.nut"]
  HB --> REC["ReconcileLines, lines.nut"]
  HB --> LOAN["Repay surplus loan"]
  REC -->|"log a record per line"| LOG["ai.log on the panel bus"]
  LOG --> ST["rail_steward.rhai"]
  ST -->|"openttd.ai.set_setting, gated"| SET
```

- **Heartbeat** (`main.nut` `Start`). Every round reads the settings again (`Behaviour`), then:
  the planner's air pair, freight lines (`fr_*` to `fr16_*`) and passenger rail first, then the
  bot's own lines and buses, the fleet, line reconciliation and the loan. Old vehicles are renewed
  by the game's own autorenew.
- **Rail a train can always run** (`rail.nut`). No 90-degree turn anywhere (`Turns90`, because
  `pf.forbid_90_deg` is on by default). Termini with two platforms joined by a throat with path
  signals. The laid line is walked (`VerifyRailLine`) before a train is bought. The depot stands
  behind a platform. Platform length and wagons follow demand (`PlatformPlan`).
- **Lines as desired state** (`lines.nut`). Each line has a slot and logs a record
  (`PrismaticAI: rail line <slot>: label=...|a=...|...|state=...`) when built and every game month.
  The settings `line<N>_trains` and `line<N>_wagons` are targets; the bot clones, resizes, sells, or
  closes a line to match, removing only what the line owns: its track (a level crossing keeps its
  road), its own platforms (`AIRail.RemoveRailStationTileRectangle`, never a whole joined station)
  and its throats and depot. The bot never decides there; it reconciles.
- **Events are read, and vehicles that cannot earn are dealt with** (`events.nut`). Each heartbeat
  drains the game's events. A lost vehicle's line is checked with the builders' own checks
  (`VerifyRailLine` lays a missing piece again, `RailWalk` follows the track from one station to
  the other, `RepairDepot` joins or rebuilds the depot); a train whose line cannot be repaired is
  sold and the line gets no new train until a monthly walk finds it whole; a line whose trains get
  lost on a track that does join its stations takes no new train either. A losing vehicle on a
  broken route is sold; on a whole one the fleet's two-year rule and the steward judge it. Once a
  month a vehicle stopped in a depot with no orders gets a line's orders or is sold.
- **Every build step checks the game's answer.** A step that fails is logged and skipped; the
  API's return values are the source of truth (header of `main.nut`).

Install, the settings table and the rail rules in full are in
[`tools/research/prismatic-ai/README.md`](tools-research-prismatic-ai-README); the rail
reasoning is in [`../rail-steward.md`](research-rail-steward).

## Where it lives

| File | What it holds |
|---|---|
| [`PrismaticAI/info.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/info.nut) | name, API version, every setting |
| [`PrismaticAI/main.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/main.nut) | the heartbeat and the starter route |
| [`PrismaticAI/rail.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/rail.nut) | termini, the A* line search, laying, the walk check, depots, trains |
| [`PrismaticAI/lines.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/lines.nut) | line slots, the record, `ReconcileLines` |
| [`PrismaticAI/events.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/events.nut) | the game's events: lost and unprofitable vehicles, line repair, vehicles with no orders |
| [`PrismaticAI/fleet.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/fleet.nut) | road and air capacity from waiting cargo and the link graph |
| [`PrismaticAI/roadstop.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/roadstop.nut), [`intercity.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/intercity.nut), [`air.nut`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/PrismaticAI/air.nut) | bus stops and depots, intercity roads, airports |
| [`install`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/prismatic-ai/install) | links the bot into the personal `ai/` folder; `--check` verifies it |
| [`tools/research/mcp-rhai/src/panel_bot.rs`](https://github.com/korczis/OpenTTD/blob/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/tools/research/mcp-rhai/src/panel_bot.rs) | the panel side: planned start, settings, running bots |

## How it is tested

- There are no unit tests of the Squirrel code. It is exercised by games.
- `tools/research/mcp-duel --months 12 --seed 4242` plays a game with the bot against an
  unplanned copy of itself or another AI ([Duels](research-mechanisms-duels)); the records are under
  [`research/results/`](https://github.com/korczis/OpenTTD/tree/03a8b1682c45adaa94c84cbf0f40058dc8d4462d/research/results).
- `cargo test` in `tools/research/mcp-rhai` runs the Rhai side that reads the bot's records
  (`rail_*` tests on fixtures in `main.rs`).
- `tools/research/prismatic-ai/install --check` exits 0 when the game loads this checkout's bot.
- `tools/research/mcp-carryout-check` checks that proposed settings reach the running bot only
  through the gate.

## Related

- [Planner and AlgoGlyph](research-mechanisms-planner-and-algoglyph),
  [Rail steward and monitor](research-mechanisms-rail-steward-and-monitor), [Duels](research-mechanisms-duels),
  [Approval gate](research-mechanisms-approval-gate)
- [Desired-state reconciliation](research-concepts-desired-state-reconciliation),
  [Deterministic lockstep](research-concepts-deterministic-lockstep),
  [Human in the loop](research-concepts-human-in-the-loop)
- Knowledge
  [`rail-lines-a-train-can-turn-on`](ai-repo-knowledge-curated-rail-lines-a-train-can-turn-on),
  [`the-bots-rail-pathfinder-lays-plain-track-only`](ai-repo-knowledge-curated-the-bots-rail-pathfinder-lays-plain-track-only)

---

**Linked from 8 document(s):** [Co-play: the owner and the bot in one company](research-coplay) · [Desired-state reconciliation](research-concepts-desired-state-reconciliation) · [Digital twin testbed](research-concepts-digital-twin-testbed) · [Duels](research-mechanisms-duels) · [Mechanisms](research-mechanisms-README) · [Planner and AlgoGlyph](research-mechanisms-planner-and-algoglyph) · [Rail steward and monitor](research-mechanisms-rail-steward-and-monitor) · [Research / validation layer](research-README)
