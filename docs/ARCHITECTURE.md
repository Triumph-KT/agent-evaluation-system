# Architecture

```mermaid
flowchart LR
  CL[Clients] --> CA[Client app: React + FastAPI]
  TEAM[Our team] --> DB[Dashboard: React + FastAPI]
  CA --> PG[(PostgreSQL: accounts, projects, results)]
  DB --> PG
  CA --> OBJ[(Object storage: run records, client files, backups)]
  DB --> OBJ
  DB -->|starts the same programs a person would run| ENG[Engine: core + agent types]
  ENG -->|writes append-only records| OBJ
  ENG --> HOST[Framework host]
  HOST --> CON[Connector: one of eight frameworks]
  CON --> GW[Model gateway]
  CON --> TOOLS[Tool server: MCP]
  TOOLS --> GATE[Approval gate]
  TOOLS --> SYS[Client systems: help desk, orders]
  GW --> API[Model API]
  CLIENTDIR[One folder per client: rules, data, cases] --> ENG
```

| Part | Design |
|---|---|
| Engine (`core`) | The same for every client and names none. Discovery, drafting, evals, held-out check, experiments, report card, run records |
| Agent type | Tools, code grading and drafting prompts shared by every client of one kind of agent. Customer support is the worked example |
| Client folder | Everything particular to one client: policies, approval rules, data, test cases, thresholds. Real clients' folders stay outside the repository |
| Two web apps | A team dashboard and a separate client app, with separate sign-in, roles and cookies, over the same database |
| Storage | PostgreSQL for what is searched and totalled; S3-compatible object storage for the files themselves |
| Run records | Append-only. A run, its judge exchange, its cost and its approvals are each saved as a new dated record |
| Tool server | Speaks MCP. A new outside system is a connector plus a contract file; a second help desk needed one setting changed |
| Approval gate | Applies the client's rules to the facts of a request: allow, needs approval or refuse. The strictest rule wins; unknown action or missing fact never approves |
| Grading | Code checks first for what has a definite answer (money, tickets, handoffs); a judge model for wording and policy. The judge sees the agent's instructions |
| Frameworks | Eight connectors behind one gateway, one model, one settings file and the same tools, each in its own environment because their libraries disagree |
| Cost | Price table per model; cost computed from token counts with and without prompt caching; full evals graded in a cached batch |
| CI | Lint, all tests, both web builds and TypeScript checks on every pull request; third-party actions pinned by commit |

## Safety rules built into the design
- A risky action passes the approval gate, which the model cannot override.
- The agent that does the work never grades it and never sees what it is graded against.
- Held-out cases are never used to change an agent; the agent is frozen before they are opened.
- A report card says so if the agent has changed since it was tested, and counts only results from the framework the
  agent is set to run on.
- Release thresholds are set in the engine before the first run; a client may only be stricter.

## Trust model
The made-up clients and the builder-written held-out cases mean the held-out result is not independent. The project
says so on every report card instead of claiming otherwise.
