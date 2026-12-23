# Roadmap

## Done

**Agents**
- [x] Supervisor, four specialists (research, analysis, writing, code) and a reviewer, with typed inputs and outputs
- [x] Planning: a structured plan of subtasks with dependencies, run in parallel where possible
- [x] Tool registry with eight tools, per-agent permissions, rate limits, a sandbox for code, and a log of every call
- [x] LangGraph workflow with retries, a review loop and escalation to a person

**Memory**
- [x] Working memory in Redis, scoped to one task
- [x] Long-term memory in ChromaDB, saved after each task and used to plan the next
- [x] Importance scores, decay, merging of near-duplicates, and a dashboard to view and delete memories

**Human in the loop**
- [x] Triggers: low plan confidence, repeated failure, sensitive actions, low review scores, or on request
- [x] Four levels: notify, approve action, approve plan, take over
- [x] Review queue with full context and a chat panel

**Observability**
- [x] One OpenTelemetry trace per task, with a trace explorer
- [x] Cost and performance per task, agent and model
- [x] Replay from any step, with changes and a side-by-side comparison

**Running it**
- [x] Docker Compose for the whole system, with Celery workers and crash recovery
- [x] End-to-end tests with a scripted model and with Claude
- [x] CI: lint, unit tests, end-to-end tests and the Docker build
- [x] Spending limit per specialist attempt, including for models without a known price
- [x] December 2026 upgrade: all dependencies, Docker images and CI actions; memory failures now logged
- [x] Demo video, 2:15 ([video](demo/tether-demo-small.mp4), [original script](DEMO.md))

## Next

- [ ] Login for the API and dashboards
- [ ] Cancel a running task
- [ ] A health check that also covers Postgres, Redis and ChromaDB
- [ ] Database migrations
- [ ] Count web search costs toward the spending limit
- [ ] A second model provider
