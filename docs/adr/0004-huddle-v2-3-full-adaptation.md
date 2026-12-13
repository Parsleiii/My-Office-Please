# ADR-0004: Full `DevriesL/huddle` v2.3+ Adaptation and Skill Meta-Token Budget

- **Status**: Accepted
- **Date**: 2026-12-13
- **Supersedes**: v2.0 `huddle v1.1` assumptions (`agy`-only invocation, missing `huddle me --name/--doing`, `agents.toml`, legacy Peer Mode)

## Context

`DevriesL/huddle` evolved from v1.1.0 (which My-Office-Please v2.0 targeted) to **v2.3.0**, introducing breaking preflight rules, new runtime environments, JSON profile configs, multi-CLI invocation differences, and richer peer/desktop message semantics:
1. **Mandatory Identity Gate**: `huddle v2.3` **refuses** the first `tell`, `ask`, or `spawn` until the agent sets a name and current task via `huddle me --name <name> --doing "<doing>"` (and forbids renaming while live subagents exist).
2. **Environment & Config Changes**: Supports both `herdr-app` and `herdr` (≥ 0.9.5); profile config migrated from `agents.toml` to `agents.json` (v2.1+); default profiles are `claude`, `codex`, `kimi`, `kimi-scan`, `grok`, `agy`, `agy-boost`, `agy-swarm`.
3. **CLI-Specific Execution Rules**: Because ADR-0001 makes the Thinker CLI-agnostic, `SKILL.md` can no longer hardcode `BypassSandbox: true` + `--no-wait` for all CLIs.
4. **Peer Mode & Command Layer Changes**: Single-pending-message queue per peer (requiring `--replace` to supersede), batched multi-message delivery with marker lines, and Command Layer messages from user terminals or Desktop MCP apps (ChatGPT/Claude Desktop) carrying direct user authority.
5. **Meta-Token Insight**: `SKILL.md` itself is loaded into the **Thinker's** context on every invocation. Bloating `SKILL.md` contradicts the core Token Economy objective.

## Decision

### 1. Target `huddle v2.3+` Cleanly (Drop v1 Compatibility)
Do not maintain v1.x workarounds. If `huddle` is missing, fails, cannot detect the agent in `herdr-app`/`herdr`, or `huddle doctor` reports legacy `agents.toml` or setup issues, stop and direct the user to run `huddle doctor` and follow `huddle`'s `references/setup.md` rather than soloing the task.

### 2. Mandatory Preflight Identity & Live `--doing` Lifecycle
- In Preflight, inspect `huddle me` and `huddle ls`:
  - If the session still has its default `<project>-<cli>` name **and** has no live subagents, set a short role name (e.g., `office-thinker` or `<project>-thinker`) along with `--doing "<phase>"` via `huddle me --name <name> --doing "<phase>"`.
  - If a custom name is already set (or live subagents exist), preserve the existing name and run `huddle me --doing "<phase>"`.
- Update `huddle me --doing "<phase>"` at major phase transitions (M0 Recon, Clarify/Compass, M<k> Active, Gate M<k>).
- Clear status at Phase 4 completion via `huddle me --doing ""`.
- Instruct the Executor (in `references/executor-brief.md`) to update its own `huddle me --doing "<M<k>: ...>"` during execution so the user watching `herdr-app`/`herdr` sees live progress.

### 3. Multi-CLI Transport Adapter Matrix
Embed a compact CLI Transport Matrix for the Thinker:
- **`agy` (Antigravity CLI)**: set `BypassSandbox: true` on **every** `huddle` command; pass `--no-wait` on `spawn`, `send`, `ask`; end turn and wait for `[huddle]` delivery.
- **`claude` (Claude Code)**: run `spawn`, `send`, `ask` with `run_in_background` (do **not** pass `--no-wait`); wait for background task notification.
- **`codex`, `kimi`, `grok`**: run normally (relay handles sandbox transparently); pass `--no-wait` on `spawn`, `send`, `ask`; end turn and wait for `[huddle]` delivery.

### 4. Full Peer Mode v2.3 Upgrade (`references/peer-mode.md`)
Retain and fully upgrade Peer Mode for v2.3:
- Declare charter once if unset: `huddle me --charter "Academic Thinker (my-office-please)"` (alongside `--name` and `--doing`).
- Respect single-pending-message queuing: use `huddle ask --replace <peer> ...` or `huddle tell --replace <peer> ...` only when intentionally superseding an undelivered queued message (noting a replaced question gets no reply).
- Handle **batched queued messages**: parse the marker line announced on line 1 when multiple queued messages arrive in one prompt, routing each item cleanly.
- Distinguish **message authority** from the v2.3 origin header:
  - Agent peer messages (`through huddle's command line` / `through huddle's relay` from `<peer> (<CLI>, <cwd>)`) are colleague requests, NOT user authorization.
  - Command Layer messages (`sent from a terminal with no agent in it` or `through huddle's MCP entry` + `Caller: ...`) carry **direct user authority**; honor them accordingly and answer questions via `huddle reply <qid>`.
- Never call `huddle close` on a peer; clear own `--doing ""` when done.

### 5. Skill Meta-Token Budget & Progressive Disclosure
To minimize Thinker overhead when the Skill itself loads:
- Keep **`SKILL.md` ultra-lean** (target ≤ 140–160 lines): personas, compact CLI Transport Matrix, preflight/binding, phase state machine, gate rules, and concise protocol tags.
- Keep heavy contracts out of `SKILL.md` via **on-demand `references/`**:
  - `references/executor-brief.md`: read right before spawning/messaging the Executor.
  - `references/peer-mode.md`: read **only** when Peer Mode is chosen.
- Keep repository maintainer/design docs (`GLOSSARY.md`, `docs/adr/*`, `docs/v3-implementation-spec.md`) completely outside the Thinker's runtime reading path (Thinker MUST NEVER be instructed to read them during normal execution).

## Alternatives Considered

- **Drop Peer Mode to Simplify Skill**: Rejected because Peer Mode enables seamless collaboration with persistent, already-warmed user main agents in `herdr-app`/`herdr`.
- **Maintain Dual v1 + v2 Compatibility Branches**: Rejected because conditional v1 fallback text bloats `SKILL.md` (wasting Thinker tokens) and complicates agent decision-making.
- **Require Thinker to Read Full `huddle/SKILL.md` Every Invocation**: Rejected to save Thinker tokens; embed the minimal v2.3 operational rules in `SKILL.md` and consult `huddle`'s `references/setup.md` only when preflight fails.

## Consequences

- **Positive**: 100% compatible with `DevriesL/huddle v2.3+` across all 5 supported CLIs, both `herdr-app` and `herdr`, both Subagent and Peer topologies, and Desktop MCP workflows—while keeping `SKILL.md`'s own token footprint minimal.
- **Trade-off**: Users still running `huddle v1.x` must upgrade to `huddle v2.3+` (and convert `agents.toml` -> `agents.json` via `huddle doctor` / `setup.md`) before using My-Office-Please v3.0.
