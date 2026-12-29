# Project State

## Version pins
- Mod: Epic Fight 20.15.5 (Minecraft 1.20.1, Forge 47.4.4, GPL-3.0)
- Engine: EaglercraftX 1.8.8 (browser edition; exact build to be pinned — see Open Questions)
- Instruction set: MCA-INST-v1.0 (`AGENTS.md`)

## Environment facts
- Epic Fight 20.15.5 source/assets: to be located and pinned (upstream repository + commit) — Session 1 task.
- Engine build provenance: to be recorded in Session 1.
- Nothing has been built yet; this repository is the starting point.

## Established decisions
- D-001 (2026-12-28): The mod's Java code never executes in the engine; translation only. Reason: project law (AGENTS.md, Law 1).
- D-002 (2026-12-28): Epic Fight is the first passenger of a generic compatibility layer, not the goal. Reason: owner's motto — "This is not just a mod."
- D-003 (2026-12-28): Artifacts (mappings, logs, reports, code) in English; conversation with the owner in Arabic. Reason: record precision + owner's working language.

## Backlog
1. Session 1 — ground truth: pin the Epic Fight 20.15.5 source location/commit and the engine build; create the repository skeleton (AGENTS.md, Part 16).
2. Animation subsystem inventory → `inventories/animation.md`.
3. First CR batch for the animation subsystem; design the layer animation schema → `mappings/animation.md`.
4. Combat subsystem inventory and CRs.

## Open questions
- Exact engine build to target, its provenance, and how to rebuild it. (Needed by: Session 1)
- Definitive Epic Fight 20.15.5 source location (upstream repository + commit) for all anchors. (Needed by: Session 1)
- Tick/frame conversion rules (T-rules) between mod timing and engine timing. (Derived during animation CRs)

## Owner-added shared context
- 2026-12-30: `VIDEO_PUBLISHING.md` — the owner's standing guidance for any agent that publishes mod-showcase videos to his YouTube channels (kimr Mod / Modetaris): search-first human titles, mandatory Modetaris app mention + download link in every description, morning scheduling per audience timezone, long-form thumbnail rules. Unrelated to the Epic Fight workload; do not delete.

## Changelog
- 2026-12-28: Repository bootstrapped. `AGENTS.md` (MCA-INST-v1.0) committed; `CONTEXT.md` created with initial pins, decisions, and backlog; README updated.
