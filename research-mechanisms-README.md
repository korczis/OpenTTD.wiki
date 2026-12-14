# Mechanisms

The working parts of this research fork, one page each. A mechanism here is something concrete
that runs: a server compiled into the game, a gate a change has to pass, a script that keeps a
railway paying. Each page says what it is, why it exists, how it works (with a diagram), where it
lives in the code, and how it is tested. Most of it is **RESEARCH-ONLY**: the engine parts compile
only with `OPTION_RESEARCH_INSTRUMENTATION=ON` and `OPTION_PRISMATIC_MCP_SERVER=ON`, and the tools
under `tools/research/` are never part of a default or release build. The ideas behind several
mechanisms are explained on their own in [`../concepts/`](research-concepts-README).

## How they connect

```mermaid
flowchart TB
  MCP["MCP server in the engine"] --> GATE["Approval gate"]
  PANEL["Control panel"] -->|"bearer token, MCP JSON-RPC"| MCP
  PANEL --> GATE
  PANEL --> BUS["Event bus and store"]
  HUB["Hub"] -->|"every panel and MCP server"| PANEL
  HUB --> BUS
  RHAI["Rhai scripting"] --> PANEL
  RHAI --> HUB
  PLAN["Planner and AlgoGlyph"] -->|"reads the live game"| PANEL
  PLAN -->|"bot settings"| AI["PrismaticAI"]
  BUS -->|"stored readings"| PLAN
  STEW["Rail steward and monitor"] -->|"runs as Rhai services"| RHAI
  STEW -->|"line targets, gated"| AI
  AI -->|"commands through the Script API"| MCP
  DUEL["Duels"] --> PANEL
  DUEL -->|"reads its record"| BUS
  DUEL --> SURF["Published surfaces"]
  VAL["Validation gate"] --> SURF
  MAJ["Majordomus supervision"] --> VAL
  BUS -->|"digest"| MAJ
  STEW -->|"rail problems"| MAJ
  RW["Real-world scenario"] -->|"a real place as the map"| PLAN
  RW -->|"/realworld, its routes"| PANEL
  STRAT["Strategist and blackboard"] -->|"runs in the panel, reads the game"| PANEL
  STRAT -->|"the planner in process"| PLAN
  STRAT -->|"records, announce, peer plans"| MAJ
  DIG["Strategy digest"] -->|"runs as a Rhai service"| RHAI
  DIG -->|"digests, alerts"| MAJ
```

## The pages

| Mechanism | In one line |
|---|---|
| [MCP server in the engine](research-mechanisms-mcp-server-in-the-engine) | A compile-gated loopback MCP server inside the game: live resources, commands and the Script API as tools |
| [Approval gate](research-mechanisms-approval-gate) | Every change waits for the operator, bound to its exact arguments, then runs through the game's command system |
| [Control panel](research-mechanisms-control-panel) | One Rust binary that runs a game and serves its web window and HTTP API, every route declared once |
| [Hub](research-mechanisms-hub) | One WebSocket JSON-RPC surface over every instance, with fleet-wide events and a duplicate-building audit |
| [Event bus and store](research-mechanisms-event-bus-and-store) | Every panel event on a ZeroMQ socket and in a DuckDB file, decisions published as data |
| [Rhai scripting](research-mechanisms-rhai-scripting) | Scripts that drive a game, with functions derived from the live panel, run and hot-reloaded from the Scripts page |
| [Planner and AlgoGlyph](research-mechanisms-planner-and-algoglyph) | Route candidates priced from the game's formulas, a portfolio within a budget, AlgoGlyph kernels for the hard parts |
| [Strategist and blackboard](research-mechanisms-strategist-and-blackboard) | A panel thread that keeps the long-term plan current and posts it, with town warnings and tuning proposals, on a blackboard scripts and pages share |
| [Service self-evaluation](research-mechanisms-service-self-evaluation) | The panel's Rhai services judged by what followed their actions, scored in the store, thresholds derived from it, a persistently poor service said and never silenced |
| [Strategy digest](research-mechanisms-strategy-digest) | A Rhai service that tells the owner every game week, month and quarter how the strategy is doing, what it changes and what waits for approval, and escalates when it fails |
| [PrismaticAI](research-mechanisms-prismatic-ai) | The owner's company AI, steered by its settings, building rail lines a train can always run |
| [Rail steward and monitor](research-mechanisms-rail-steward-and-monitor) | Rhai services that set each rail line's target and report what is wrong to the board |
| [Duels](research-mechanisms-duels) | The planned bot against an unplanned one on the same map, from a held start, recorded as evidence |
| [Validation gate](research-mechanisms-validation-gate) | Four cost tiers behind `tools/gate.sh`, a fail-closed status vocabulary, every web page driven in a browser |
| [Published surfaces](research-mechanisms-published-surfaces) | Site, wiki and in-document tables generated from the repository, checked on every commit |
| [Majordomus supervision](research-mechanisms-majordomus-supervision) | The `.ai/` layer, scoped tasks, handovers, hooks and the board, as this fork uses them |
| [Real-world scenario](research-mechanisms-real-world-scenario) | A place name becomes a map from OpenStreetMap and Copernicus GLO-30, every entity labelled OBSERVED, DERIVED, INFERRED or HYPOTHETICAL |

---

**Linked from 4 document(s):** [A real game: a real opponent, over the real internet](research-real-game) · [Capability matrix: what every capability runs on today](research-capability-matrix) · [README](Home) · [Research / validation layer](research-README)
