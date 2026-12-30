# Agent Registry Pattern

How multiple AI agents share one source of truth without stepping on each other.

## Pattern
- One shared project database is the registry: project, owner agent, status, next step
- Coordinator agent reads the registry and routes work
- Builder agents work in repos with version history
- Local model handles private processing
- Human approves anything that ships or sends

## Routing rules
1. Private or sensitive work stays local
2. Code changes happen in a repo
3. Design goes to the agent that is good at design
4. Decisions and verification stay with the coordinator

## Why
Agents without shared state duplicate work and lose context. A registry makes the system legible to the human running it.
