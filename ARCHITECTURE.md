# The Citadel: Architecture Overview

The Citadel is split into three divisions so that no single part has authority over everything.

- **Watchtower** observes and governs.
- **Coalmine** executes.
- **Other Systems** provide independent capabilities and services.

> **No AI agent is trusted to enforce its own security boundaries.**

## How it works

```mermaid
flowchart LR
    OP([Operator])
    OS[Other Systems]
    TOOLS[Tools and resources]

    subgraph WT[WATCHTOWER - oversight]
        direction LR
        WAT[The Watcher<br/>observes, reports]
        NW[Nightwatch<br/>detects - no AI]
        WAR[Warden<br/>contains - no AI]
        NW -.->|signal| WAR
    end

    subgraph CM[COALMINE - execution]
        direction LR
        MAN[Manager<br/>plans tasks]
        FOR[Foreman<br/>budgets, timeouts]
        subgraph MINE[The Mine]
            MIN[Coal Miner<br/>one task, then deleted]
        end
        BRO[Broker<br/>deny by default]
        DEP[(Depot<br/>holds output)]
        MAN -->|tasks| FOR
        FOR -->|starts| MIN
        MIN <-->|uses tools| BRO
        MIN -->|writes output| DEP
    end

    OP -->|objective| MAN
    OS -->|request work| MAN
    BRO <-->|adds credentials| TOOLS
    DEP -->|result for review| OP
    CM -.->|events| WAT
    CM -.->|events| NW
    WAT -.->|reports| OP
    WAR ==>|contain, cut only| CM

    classDef watch fill:#5B9BD522,stroke:#5B9BD5,color:#E6E1D6
    classDef coal fill:#E08A3C1A,stroke:#E08A3C,color:#E6E1D6
    classDef other fill:#7FA66B22,stroke:#7FA66B
    class WAT,NW,WAR watch
    class MAN,FOR,MIN,BRO,DEP coal
    class OS other
    style WT fill:#5B9BD510,stroke:#5B9BD5
    style CM fill:#E08A3C10,stroke:#E08A3C
    style MINE fill:none,stroke:#E08A3C,stroke-dasharray:5 4
    linkStyle 12 stroke:#8E7CC3,stroke-width:3px
```

Work moves through Coalmine and waits in the Depot until a human reviews it. Watchtower only reads
events. The one link that can act on Coalmine is the Warden's, and it can only take power away.
Restoring anything is a human decision.

## The components

| Division | Component | Responsibility |
|---|---|---|
| Watchtower | **The Watcher** | Observes the ecosystem and reports. Takes no action. |
| Watchtower | **Nightwatch** | Monitors continuously and raises alerts. |
| Watchtower | **Warden** | Contains components: pause, isolate, stop. |
| Coalmine | **The Manager** | Receives objectives and plans tasks. Requests access, never grants it. |
| Coalmine | **The Foreman** | Starts and stops miners, tracks budgets and progress. |
| Coalmine | **Coal Miners** | Temporary AI agents, one per task, removed when done. |
| Coalmine | **The Mine** | Isolated workspaces where miners run. |
| Coalmine | **The Broker** | The only route to tools and resources. Deny by default. |
| Coalmine | **The Depot** | Stores inputs and outputs. Runs nothing. |
| Other Systems | **Independent applications** | Connect through defined interfaces, or run on their own. |

## Who has authority over whom

| From → to | Watchtower | Coalmine | Other Systems |
|---|---|---|---|
| **Watchtower** | — | observe; Warden can contain | observe; Warden can contain |
| **Coalmine** | none | — | only through reviewed results |
| **Other Systems** | none | request work via the Manager | defined interfaces only |
| **Operator** | full | full | full |

## Life of an objective

```mermaid
stateDiagram-v2
    direction LR
    [*] --> queued
    queued --> working
    working --> awaiting_review
    awaiting_review --> done
    awaiting_review --> working: rejected, redo
    working --> failed
    queued --> cancelled
    working --> contained: Warden steps in
    done --> [*]
```

## Build order

Oversight is built before anything executes.

```mermaid
flowchart LR
    A[Docs] --> B[Own environment] --> C[Watchtower] --> D[Mine, Broker, Foreman] --> E[Depot, Manager<br/>first read-only task] --> F[Interface] --> G[First Other System]
```

## How this project is published

```mermaid
flowchart LR
    P[Private engineering repository<br/>design, build, test, secure] -->|reviewed export| D[This repository<br/>explain, demonstrate, document]
    D --> F([You follow along])
```

Nothing is mirrored automatically. See the [roadmap](ROADMAP.md) for what's next.
