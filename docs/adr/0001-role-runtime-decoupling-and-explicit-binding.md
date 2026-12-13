# ADR-0001: Role–Runtime Decoupling and Explicit Executor Binding

- **Status**: Accepted
- **Date**: 2026-12-13
- **Supersedes**: v2.0 hardcoded `agy` (Gemini) Thinker + `kimi` (Kimi) Executor coupling

## Context

My-Office-Please v1.0 and v2.0 hardcoded the **Thinker** role to Antigravity CLI (`agy` / Gemini) and the **Executor** role to Kimi Code (`kimi` / Kimi). This created two limitations:
1. Users could not freely choose which frontier model acts as Thinker (e.g., Claude Code, Codex, Gemini via `agy`, Grok, or Kimi) and which model acts as Executor (e.g., `kimi`, `codex`, `claude`, `grok`, `agy`, `agy-boost`, `agy-swarm`, or custom profiles in `agents.json`).
2. `SKILL.md` and `references/executor-brief.md` embedded CLI-specific assumptions (`BypassSandbox: true`, `--no-wait`, "Kimi Code", "`agy`") directly into persona and protocol prose, breaking portability across CLIs.

## Decision

1. **Single-Thinker Entry Topology**: The session in which the user invokes `/my-office-please` ("you") is **always the Thinker**, regardless of which CLI (`agy`, `claude`, `codex`, `kimi`, `grok`) hosts that session.
2. **Single Executor Runtime Binding**: Each task binds **one** Executor at runtime—either a `huddle` subagent profile (Subagent Mode) or an existing `huddle` main agent (Peer Mode).
3. **Fully Explicit Executor Selection (No Subjective Auto-Recommendation)**:
   - If the user explicitly names an Executor profile or peer when invoking the Skill, bind it after verifying it exists in `huddle profiles` / `huddle peers`.
   - If the user does **not** specify an Executor, the Thinker MUST run `huddle profiles` (and `huddle peers` when relevant), display the available options verbatim (with their `use` descriptions / charters), and ask the user to choose explicitly—**without** making a subjective recommendation or silently applying a hidden default.
   - The Thinker may only flag concrete capability mismatches after or alongside listing options (e.g., warning if the user selects a read-only profile such as `kimi-scan` for a task requiring file writes).
4. **Model-Agnostic Role Contracts**: `SKILL.md`, `references/executor-brief.md`, and `references/peer-mode.md` MUST refer exclusively to abstract roles (`Thinker`, `Executor`) rather than hardcoded model/CLI names, isolating CLI-specific mechanics solely to the `huddle` CLI Transport Adapter table.

## Alternatives Considered

- **Multi-Executor Switching per Milestone**: Rejected for v3.0 to keep the cognitive partnership coherent (single Executor accumulates deep workspace and Compass continuity across milestones) and avoid multi-agent handoff overhead and context duplication.
- **Reverse Entry (Start in Cheap Executor, Spawn Expensive Thinker)**: Rejected because the user interacts directly with the academic lead (Thinker) during intent clarification, strategic rulings, and final synthesis; inverting control degrades user–Thinker communication clarity.
- **Desktop MCP Dual-Main-Agent Orchestration**: Out of scope as a primary invocation path (though v2.3 Command Layer messages arriving from Desktop MCP are properly recognized in Peer/Message handling per ADR-0004).
- **Auto-Recommended or Config-File Default Executor**: Rejected to preserve full user agency and avoid stale defaults or hidden heuristics across rapidly evolving models and custom `agents.json` profiles.

## Consequences

- **Positive**: Any supported `huddle` CLI can seamlessly run as Thinker or Executor; custom user profiles in `agents.json` work out of the box with zero edits to the Skill.
- **Trade-off**: Adds one quick user selection prompt when the user invokes the Skill without naming an Executor; mitigated by allowing inline specification in the triggering prompt (e.g., naming the profile or peer directly).
