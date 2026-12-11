---
description: Diagrams of how Narrowleaf work goes from intake and grooming to delivery, review and merge.
created: 2026-12-11T11:21:11-07:00
modified: 2026-12-11T11:21:11-07:00
type: reference
---

# Intake to delivery process

The repository holds the rules: `documentation/delivery-workflow.md`, `documentation/definition-of-ready.md` and decisions 0025, 0026, 0031, 0032 and 0040. These diagrams are a map of them, so change the documents first and redraw from there.

## Intake to Ready

```mermaid
flowchart TD
  intake["Intake<br/>owner's request"] --> plan["plan-work<br/>contract, project, issues"]
  intake -.->|"a single issue"| backlog
  plan --> backlog[("Backlog<br/>Linear")]
  backlog --> groom["groom-backlog<br/>research, ask the owner"]
  groom --> classify{"Classify size<br/>Jev proposes"}
  classify -->|"fast"| fast["Fast path<br/>owner approves"]
  classify -->|"full"| junior{{"Junior engineer<br/>up to 5 rounds"}}
  junior -->|"questions answered in the issue"| junior
  fast --> ready(["Ready<br/>the owner says so"])
  junior -->|"passes"| ready

  classDef skill fill:#eeedfe,stroke:#534ab7,color:#3c3489
  classDef gate fill:#e1f5ee,stroke:#0f6e56,color:#085041
  classDef state fill:#f1efe8,stroke:#5f5e5a,color:#444441
  class plan,groom,classify,fast skill
  class junior gate
  class intake,backlog,ready state
```

- A body of work goes through `plan-work`, which merges the contract before it drafts any issue. A single issue can go straight into the Backlog.
- The owner decides Ready. The junior engineer must pass an issue first, and an issue that touches authorization or isolation also gets a fresh second reviewer.
- The fast path needs both the `Fast path` label and the `Fast path:` line in "Groomed against". Projects always take the full path.

## Ready to live

```mermaid
flowchart TD
  ready(["Ready"]) --> pickup["Pickup check<br/>blocked? stale?"]
  pickup --> build["Build<br/>branch, tests, checks"]
  build --> stickler{{"Stickler<br/>max 3 rounds"}}
  stickler -->|"departures"| build
  stickler -->|"conforms"| pr["Pull request<br/>checks must pass"]
  build -.->|"fast path skips Stickler"| pr
  pr -->|"in a project"| agent["Agent merges<br/>into project branch"]
  agent --> done["All issues Done<br/>open PR to main"]
  done --> owner{{"Owner merges<br/>into main"}}
  pr -->|"no project"| owner
  owner --> live(["Live<br/>deploys on merge"])
  owner -.->|"projects only"| retro["Retrospective<br/>if warranted"]

  classDef skill fill:#eeedfe,stroke:#534ab7,color:#3c3489
  classDef gate fill:#e1f5ee,stroke:#0f6e56,color:#085041
  classDef state fill:#f1efe8,stroke:#5f5e5a,color:#444441
  class pickup,build,agent,done,retro skill
  class stickler,owner gate
  class ready,pr,live state
```

- An issue is stale at pickup if a path it was groomed against changed, a relevant decision record changed, or the grooming date is over 14 days old. A stale issue is re-groomed first.
- Stickler checks the diff against the issue's acceptance criteria, not for general bugs. After three rounds without `Conforms`, delivery stops and asks the owner.
- The agent merges only into `project/**` branches, through `pnpm run merge-into-project-branch`. The owner merges everything into `main`, and a merge to `main` deploys to production.
- Done means merged into the project branch. It does not mean live.
