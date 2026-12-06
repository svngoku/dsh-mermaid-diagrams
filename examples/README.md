# Examples

Thirty-two diagram recipes, grouped by what you are trying to explain. Copy any block into a
chat reply inside a ```` ```mermaid ```` fence and it renders in place. Every image below
was rendered by this plugin from the `.mmd` file of the same name in this folder, so what
you see is what the plugin draws.

Each entry pairs the rendered image with its full source. The `.mmd` file of the same
name in this folder holds the same text, ready to copy.

## Contents

- [Understand a system](#understand-a-system)
- [Agents and automation](#agents-and-automation)
- [Model data and code](#model-data-and-code)
- [Plan and track work](#plan-and-track-work)
- [Weigh options and explain a decision](#weigh-options-and-explain-a-decision)
- [Communicate results](#communicate-results)

## Understand a system

Show what the parts are, who talks to whom, and in what order.

### architecture

Boxes-in-groups view of services and stores. Use it for a deployment or a module boundary map; icons are built in (cloud, server, database, disk).

![architecture](../docs/images/examples/architecture.png)

```text
architecture-beta
  group backend(cloud)[Backend]
  service actions(server)[Actions] in backend
  service db(database)[Convex DB] in backend
  actions:R --> L:db
```

### architecture services

The same view with three services in one group, when you need the request path through a backend.

![architecture-services](../docs/images/examples/architecture-services.png)

```text
architecture-beta
  group api(cloud)[API]
  service gateway(server)[Gateway] in api
  service workers(server)[Workers] in api
  service db(database)[Database] in api
  gateway:R --> L:workers
  workers:R --> L:db
```

### c4 context

Who uses the system and what it depends on. The cheapest way to frame an architecture conversation.

![c4-context](../docs/images/examples/c4-context.png)

```text
C4Context
  title System context
  Person(user, "User")
  System(app, "Web app")
  System_Ext(billing, "Billing")
  Rel(user, app, "Uses")
  Rel(app, billing, "Charges")
```

### sequence auth

The order of messages between actors, with an `alt` branch for the failure path. Best for auth, payments, webhooks, retries.

![sequence-auth](../docs/images/examples/sequence-auth.png)

```text
sequenceDiagram
  participant U as User
  participant W as Web app
  participant A as Auth service
  participant D as Database
  U->>W: Sign in
  W->>A: Verify credentials
  A->>D: Load account
  D-->>A: Account row
  A-->>W: Session token
  W-->>U: Signed in
  alt Token expired
    W->>A: Refresh token
    A-->>W: New token
  end
```

### swimlane checkout

Who does what, laid out by team or system. Good for cross-team hand-offs and order lifecycles.

![swimlane-checkout](../docs/images/examples/swimlane-checkout.png)

```text
swimlane-beta LR
  subgraph Customer
    Browse[Browse catalogue]
    Pay[Pay]
  end
  subgraph Warehouse
    Pick[Pick items]
    Ship[Ship order]
  end
  subgraph Finance
    Invoice[Raise invoice]
  end
  Browse --> Pay
  Pay --> Pick
  Pick --> Ship
  Pay --> Invoice
```

### eventmodeling cart

Commands, events and read models over time. Good for event-driven systems and for spotting a missing event.

![eventmodeling-cart](../docs/images/examples/eventmodeling-cart.png)

```text
eventmodeling
tf 01 ui CartUI
tf 02 cmd AddItem [[AddItem01]]
tf 03 evt ItemAdded [[ItemAdded]]
data AddItem01 {
  description: 'john'
  price: 20.4
}
data ItemAdded {
  description: string
  price: number
}
```

### flowchart decision

A decision with a loop back to the start. Use it for rollout rules, triage and gating logic.

![flowchart-decision](../docs/images/examples/flowchart-decision.png)

```text
flowchart TD
  Q{Feature behind a flag?}
  Q -- Yes --> A[Ship to 5% of users]
  Q -- No --> B[Keep on the main branch]
  A --> C{Error rate under 1%?}
  C -- Yes --> D[Raise to 100%]
  C -- No --> E[Roll back]
  D --> F[Remove the flag]
  E --> B
```

## Agents and automation

Who is doing the work, which tools they call, and where a human still decides.

### agentflow review

One agent with a loop: gather, analyse, lint, and either post the review or fix and try again. `shape` names the kind of step (input, task, tool, decision, action, refdoc), so a reader sees where an LLM call, a tool call and a branch sit.

![agentflow-review](../docs/images/examples/agentflow-review.png)

```text
agentflow-beta TB
  flow reviewer["Review Agent"]
    changes["Gather changes"]@{ shape: input }
    analyze["Analyze the diff"]@{ shape: task }
    lint["run_linter"]@{ shape: tool }
    guide["House style"]@{ shape: refdoc }
    ok["Clean?"]@{ shape: decision }
    fix["Apply fixes"]@{ shape: task }

    changes --> analyze --> lint --> ok
    ok -- yes --> review["Post review comment"]@{ shape: action }
    ok -- no --> fix --> analyze
    analyze -.- guide
  end
```

### agentflow release

Work passing between two agents, with a tool and a reference document attached to the drafting step, and a decision gating the publish.

![agentflow-release](../docs/images/examples/agentflow-release.png)

```text
agentflow-beta TB
  brief["Release brief"]@{ shape: input }
  flow writer["Drafting Agent"]
    draft["Draft the notes"]@{ shape: task }
    lookup["changelog_search"]@{ shape: tool }
    guide["Tone of voice"]@{ shape: refdoc }
    draft --> lookup
    draft -.- guide
  end
  flow reviewer["Review Agent"]
    check["Check the claims"]@{ shape: task }
    accurate["Accurate?"]@{ shape: decision }
    check --> accurate
  end
  publish["Publish"]@{ shape: action }
  brief --> writer
  writer --> reviewer
  accurate --> publish
```

## Model data and code

Agree on the schema, the object model and the lifecycle before writing code.

### er schema

Tables, keys and cardinality. Use it when a migration or a relationship needs review.

![er-schema](../docs/images/examples/er-schema.png)

```text
erDiagram
  USER ||--o{ PROJECT : owns
  PROJECT ||--o{ TASK : contains
  USER ||--o{ COMMENT : writes
  TASK ||--o{ COMMENT : receives
  PROJECT { string id PK
    string name
    string user_id FK }
  TASK { string id PK
    string title
    string status }
```

### class model

Classes, methods and how they depend on each other. Use it for the service/repository split.

![class-model](../docs/images/examples/class-model.png)

```text
classDiagram
  class Repository {
    +list(filter) Task[]
    +save(task) void
  }
  class Task {
    +string id
    +string title
    +complete() void
  }
  class Service {
    +create(input) Task
    +completeTask(id) void
  }
  Service --> Repository : uses
  Repository --> Task : stores
```

### state order

Every state and the trigger that moves between them. Use it before implementing a status field.

![state-order](../docs/images/examples/state-order.png)

```text
stateDiagram-v2
  [*] --> Draft
  Draft --> Submitted: submit
  Submitted --> Paid: payment captured
  Submitted --> Cancelled: cancel
  Paid --> Shipped: dispatch
  Shipped --> Delivered: carrier confirms
  Delivered --> [*]
  Cancelled --> [*]
```

### treeview folders

A file tree with notes. Use it to explain where code lives, without pasting screenshots of an editor.

![treeview-folders](../docs/images/examples/treeview-folders.png)

```text
treeView-beta
  app/
    routes/
      dashboard.tsx
      settings.tsx
    shared/
      ui.tsx
    main.tsx
```

### treemap repo

Relative sizes at a glance. Use it to show where a codebase or a bundle actually spends its bytes.

![treemap-repo](../docs/images/examples/treemap-repo.png)

```text
treemap-beta
"src"
    "components": 40
    "lib": 25
    "styles": 10
"tests"
    "unit": 20
    "e2e": 5
```

## Plan and track work

Turn a list of intentions into something with time, order and ownership.

### gantt plan

Dependencies and dates. Use it for a release plan or a migration with blocking steps.

![gantt-plan](../docs/images/examples/gantt-plan.png)

```text
gantt
  title Release plan
  dateFormat YYYY-MM-DD
  section Build
  Design :a1, 2026-12-01, 4d
  Implement :after a1, 8d
  Tests :after a1, 5d
  section Ship
  Staging :2026-12-15, 3d
  Launch :2026-12-18, 1d
```

### kanban board

Columns with cards. Use it to show the current state of a workstream in a review.

![kanban-board](../docs/images/examples/kanban-board.png)

```text
kanban
  todo[To do]
    t1[Write the migration]
    t2[Add indexes]
  doing[In progress]
    t3[Backfill rows]
  done[Done]
    t4[Schema design]
```

### timeline history

Milestones over periods. Use it for a roadmap, a project history or a changelog.

![timeline-history](../docs/images/examples/timeline-history.png)

```text
timeline
  title Project history
  2025-Q4 : Idea
          : Prototype
  2026-Q1 : Private beta
          : Pricing
  2026-Q2 : Public launch
          : Plugins
```

### mindmap topics

A hierarchy without edges. Use it to brainstorm and to show how a topic decomposes.

![mindmap-topics](../docs/images/examples/mindmap-topics.png)

```text
mindmap
  root((Product))
    Growth
      Onboarding
      Referrals
    Quality
      Tests
      Observability
    Cost
      Caching
      Batch jobs
```

### git strategy

Branches, commits and merges. Use it to document a branching model or a hotfix flow.

![git-strategy](../docs/images/examples/git-strategy.png)

```text
gitGraph
  commit id: "main"
  branch feature
  checkout feature
  commit id: "wip"
  commit id: "ready"
  checkout main
  merge feature
  commit id: "release"
```

## Weigh options and explain a decision

The diagrams that make a trade-off visible instead of argued.

### quadrant priorities

Two axes and four verdicts. Use it to prioritise backlog items by effort and impact.

![quadrant-priorities](../docs/images/examples/quadrant-priorities.png)

```text
quadrantChart
  title Effort vs impact
  x-axis Low effort --> High effort
  y-axis Low impact --> High impact
  quadrant-1 Plan now
  quadrant-2 Quick wins
  quadrant-3 Skip
  quadrant-4 Delegate
  Caching: [0.2, 0.8]
  Dark mode: [0.5, 0.4]
  Rewrite auth: [0.9, 0.7]
  Better logging: [0.3, 0.6]
```

### wardley map

Visibility against evolution. Use it to explain build-vs-buy and what should be commoditised.

![wardley-map](../docs/images/examples/wardley-map.png)

```text
wardley-beta
title Tea Shops' Value Chain

anchor Business [0.95, 0.63]
component Cup of Tea [0.79, 0.61]
component Tea [0.63, 0.81]
component Water [0.38, 0.89]
component Kettle [0.43, 0.35]
component Power [0.1, 0.7]

Business -> Cup of Tea
Cup of Tea -> Tea
Cup of Tea -> Water
Cup of Tea -> Kettle
Kettle -> Power

evolve Kettle 0.62
evolve Power 0.89
```

### cynefin domains

Sort problems into clear, complicated, complex, chaotic and confusion. Use it to decide how to approach an incident or a strategy.

![cynefin-domains](../docs/images/examples/cynefin-domains.png)

```text
cynefin-beta
  title Incident response
  complex
    "Investigate root cause"
    "Run a chaos experiment"
  complicated
    "Analyze performance data"
    "Ask an expert"
  clear
    "Restart the service"
    "Apply the known fix"
  chaotic
    "Page the on-call engineer"
  confusion
    "Unknown failure mode"
```

### venn feature

Overlapping constraints. Use it for build/no-build calls and for scope discussions.

![venn-feature](../docs/images/examples/venn-feature.png)

```text
venn-beta
  title What makes a feature worth building
  set Desirable
  set Feasible
  set Viable
  union Desirable,Feasible["Buildable"]
  union Desirable,Viable["Wanted"]
  union Desirable,Feasible,Viable["Ship it"]
```

### requirement spec

A requirement, an element and a satisfaction link. Use it when a spec needs traceability.

![requirement-spec](../docs/images/examples/requirement-spec.png)

```text
requirementDiagram
  requirement save_draft {
    id: 1
    text: A draft is saved locally
    risk: medium
    verifymethod: test
  }
  element editor {
    type: module
  }
  editor - satisfies -> save_draft
```

### ishikawa cause

Cause and effect by category. Use it for postmortems and for recurring bugs.

![ishikawa-cause](../docs/images/examples/ishikawa-cause.png)

```text
ishikawa-beta
  Login failures
  People
    Forgot password
    Shared accounts
  Process
    No retry
    Timeouts too low
  Technology
    Token expiry
    Clock skew
```

## Communicate results

Numbers and journeys, in the form a reader can take in at a glance.

### pie budget

Parts of a whole, for up to about six slices. Use it sparingly: a table is often better.

![pie-budget](../docs/images/examples/pie-budget.png)

```text
pie showData title Time budget
  "Features" : 45
  "Bugs" : 30
  "Tech debt" : 20
  "Support" : 5
```

### sankey costs

Flows that split. Use it for cost allocation, traffic sources and conversion paths.

![sankey-costs](../docs/images/examples/sankey-costs.png)

```text
sankey-beta
Infrastructure,Compute,48
Infrastructure,Storage,22
Team,Engineers,90
Team,Tools,10
```

### xychart growth

A series over time, as bars, a line or both. Use it for weekly active users, latency, revenue.

![xychart-growth](../docs/images/examples/xychart-growth.png)

```text
xychart-beta
  title "Weekly active users"
  x-axis [w1, w2, w3, w4, w5, w6]
  y-axis "Users" 0 --> 1000
  bar [120, 260, 410, 560, 720, 930]
  line [120, 260, 410, 560, 720, 930]
```

### radar skills

Several axes compared across two series. Use it for skill coverage and gap analysis.

![radar-skills](../docs/images/examples/radar-skills.png)

```text
radar-beta
  axis front["Frontend"], back["Backend"], data["Data"], ops["Ops"]
  curve now["Team now"]{70, 55, 40, 60}
  curve goal["Team target"]{85, 80, 75, 85}
  max 100
  min 0
```

### journey onboarding

Sentiment along a flow. Use it to show where users drop off and how it feels.

![journey-onboarding](../docs/images/examples/journey-onboarding.png)

```text
journey
  title First session
  section Arrive
    Open the app: 5: New user
    Pick a workspace: 4: New user
  section First task
    Create a task: 3: New user, App
    Get a result: 2: New user, App
```

### usecase goals

Actors and the goals they reach with a system. Use it to scope a feature at the start.

![usecase-goals](../docs/images/examples/usecase-goals.png)

```text
usecase-beta
direction LR
actor Customer
actor Support
systemBoundary Storefront
  Browse("Browse catalog")
  Checkout("Checkout")
end
Customer --> Browse
Customer --> Checkout
Support --> Checkout
```

### flowchart

The general-purpose one: a process with a loop. Use it when nothing narrower fits.

![flowchart](../docs/images/examples/flowchart.png)

```text
flowchart TD
  Q{Tests pass?}
  Q -- Yes --> P[Promote candidate build]
  Q -- No --> K[Keep current build]
  P --> A[Active release]
  K --> A
  A --> R[Run regression suite and log results]
  R --> M[Propose a change]
  M --> S[Compare both builds on held-out checks]
  S --> Q
```

## Notes

- Pele, the renderer, supports these types and a few more (`packet`, `railroad`);
  the full list is on [pele.run/examples](https://pele.run/examples).
- `-beta` suffixes are part of the syntax: `wardley-beta`, `cynefin-beta`, `venn-beta`,
  `treemap-beta`, `treeView-beta`, `usecase-beta`, `swimlane-beta`, `ishikawa-beta`,
  `agentflow-beta`.
- Colors come from CSS variables, so every diagram follows the light or dark theme.
  Semantic color is dropped on purpose: shapes, labels and weights carry the meaning.
- A diagram taller than 640px scrolls inside its card; **Expand** shows it whole.
