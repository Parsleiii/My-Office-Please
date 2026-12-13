# ADR-0003: `.professor/` State Persistence (Executor-Owned) and Compass Delta Protocol

- **Status**: Accepted
- **Date**: 2026-12-13
- **Supersedes**: v2.0 full-Compass repasting on every ruling and milestone gate

## Context

In v2.0, the Thinker repasted the entire **Compass (思想纲领)** into every `[RULING]`, `[ADOPTED]`, `[FINAL RULING]`, `[GATE: REVISE]`, and `[GATE: PASS]` message. Over multi-milestone research sessions this caused:
1. Repeated output and input token overhead for the Thinker.
2. Zero persistent on-disk record of strategic decisions and axioms after a session ended, making multi-day academic projects hard to resume or audit.

However, persisting state into the workspace introduces three risks: violating the Thinker's Zero-Execution / Single-Writer rule, polluting Git-tracked academic repositories, and failing on purely conceptual tasks without a workspace.

## Decision

1. **Canonical Directory Name — `.professor/`**:
   - Store minimal governance state under `<workspace>/.professor/` (explicitly **not** `.office/`).
   - Fixed minimal files:
     - `.professor/compass.md` — canonical versioned Compass & Rulings Ledger (always maintained when a writable workspace exists).
     - `.professor/recon.md` — optional extended reconnaissance notes produced during M0 Recon when details exceed the bounded `[RECON-BRIEF]` message.
   - Do **not** proliferate per-milestone archive dumps unless the user explicitly asks.
2. **Executor-Owned Single-Writer Maintenance**:
   - Under Zero-Execution and the Single-Writer Rule, **only the Executor creates and updates `.professor/compass.md` and `.professor/recon.md`**, strictly mirroring the Thinker's authoritative Compass v1 and subsequent Compass Deltas.
   - `.professor/` is automatically included in the Executor's allowed write scope alongside milestone `Writable Scope`.
3. **Compass Delta Protocol over `huddle`**:
   - **Compass v1**: Thinker sends the complete Compass v1 once when issuing M1 (and directs Executor to persist it to `.professor/compass.md`).
   - **Compass v2+**: On every subsequent ruling, adoption, or gate adjustment, Thinker sends **only the Compass Delta** (`Compass v<k> -> v<k+1>` + exact added/changed axiom or bullet) rather than repasting the full Compass.
   - Executor updates `.professor/compass.md` accordingly and echoes the current version tag (e.g., `Compass Version: v<k>`) in subsequent deliveries to confirm sync.
4. **Startup Resume vs. Archive Policy**:
   - During Preflight / M0 startup, check whether `.professor/compass.md` already exists in the workspace (delegated to Executor in M0 or checked minimally).
   - If found, Thinker asks the user whether to **Resume** from the existing Compass or **Archive & Start Fresh** (Executor moves old file(s) to `.professor/archive/<timestamp>-...` before creating a new `v1`).
5. **Post-Task Retention & Git Hygiene**:
   - Retain `.professor/` after Phase 4 so the user can review strategic rulings or resume later.
   - Never silently modify `.gitignore`; instead, explicitly remind the user in Phase 4's final synthesis that `.professor/` files exist in the workspace (so they can check `git status` and decide whether to commit, ignore, or remove them).
6. **Pure Conceptual Task Graceful Degradation**:
   - When a research task is purely conceptual with no writable workspace directory, skip `.professor/` file persistence and seamlessly degrade to **Chat-Only Compass Delta** (still transmitting Compass v1 once and Deltas thereafter).

## Alternatives Considered

- **Pure Chat-Only Delta (No On-Disk Persistence)**: Rejected because long-running academic research benefits greatly from a durable, resumable `.professor/compass.md` audit trail.
- **Full `.professor/` Dossier (`evidence-M1.md`, `evidence-M2.md`, etc.)**: Rejected to keep workspace footprint minimal and avoid extra file churn.
- **Always Repasting Full Compass on Every Turn**: Rejected due to unnecessary Thinker output/context bloat across turns.
- **Auto-Deleting `.professor/` on Phase 4**: Rejected because users often revisit Compass rulings across days or paper revisions.

## Consequences

- **Positive**: Cuts repetitive Compass token overhead, preserves Single-Writer & Zero-Execution purity, enables multi-session continuity, and gives the user a clean academic decision log in `.professor/compass.md`.
- **Trade-off**: Introduces an untracked `.professor/` folder in Git repos; mitigated by never touching `.gitignore` silently and explicitly surfacing a `git status` note in Phase 4.
