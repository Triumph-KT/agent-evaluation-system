# Verdictlab

Builds and evaluates AI agents for a business job, from the first discovery call to a tested **ship or don't ship**
decision with a report card.

**Live:** https://agents.siliktech.com · **Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

## What it does
1. Discovery: call notes, example messages and policies become a specification and the marks an agent must reach,
   agreed before the agent is built.
2. Build: an agent is set up for that one job. Risky actions wait for a person.
3. Evaluate: every test case is run several times and graded by code and by a judge model.
4. Compare: cheaper or faster setups (models, caching, eight agent frameworks) count only if they pass again.
5. Held-out check: unseen cases, run once. A failure means don't ship.
6. Report card: results, failures, security review and the recommendation.

## The one rule
The agent that does the work never grades itself, never sees what it is graded against, and cannot override the
approval gate. Release thresholds are fixed in code before the first run and may only be made stricter.

## What works today
| Area | State |
|---|---|
| Customer support agents | Working, tested with made-up clients on the Claude Agent SDK |
| Team dashboard and client app | Working; dashboard deployed with team sign-in |
| Eight agent frameworks | Connected; each answered a real message; only one has been run through the full test cases |
| Contract extraction, database questions, public data check | Not built |
| Real payments, email sending | Not built |

All clients used so far are made up. No real client data is held in this project.

## Stack
Python 3.13 · FastAPI · PostgreSQL · S3-compatible object storage · React / TypeScript (Vite) · MCP (Model
Context Protocol) tool server · Claude Agent SDK, LangGraph, OpenAI Agents SDK, Google ADK, CrewAI, Microsoft Agent
Framework, Mastra, Vercel AI SDK · pytest · ruff · GitHub Actions

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
