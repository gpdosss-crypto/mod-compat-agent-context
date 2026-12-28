# mod-compat-agent-context

Persistent context repository for the **Mod-Compat Agent** — the agent translating **Epic Fight 20.15.5** (Minecraft 1.20.1 / Forge 47.4.4) behavior into engine-native equivalents inside the **EaglercraftX 1.8.8** browser engine, through a generic compatibility layer. The mod's Java code is never executed; it is read as a specification. "This is not just a mod." — ليس هذا مود فحسب

## Map

- `AGENTS.md` — the agent's master instruction set (authoritative).
- `CONTEXT.md` — master state: version pins, decisions, backlog, changelog.
- `mappings/` — translation mapping tables per subsystem (to be created).
- `inventories/`, `cr/`, `logs/`, `reports/`, `tools/` — inspection inventories, comparison records, session logs, verification evidence, and converters (to be created).

**Start here:** read `AGENTS.md`, then `CONTEXT.md`.
