# ADR-0002: Thinker Token Economy via Two Orthogonal Axes, Conditional M0 Recon, and Key-File Exception

- **Status**: Accepted
- **Date**: 2026-12-13
- **Supersedes**: v2.0 Thinker direct workspace grounding, full-file audit mandate, and tactical step generation

## Context

A primary economic motivation for separating **Thinker** and **Executor** is to maximize the high-cost Thinker's reasoning leverage while minimizing its token consumption (both input context growth and output volume). Auditing v2.0's [SKILL.md](../../SKILL.md) revealed three structural Thinker token leaks:
1. **Phase 1 Direct Grounding**: Thinker directly inspected workspace drafts, LaTeX, notes, and experiments, pulling tens of thousands of raw tokens into its context window—tokens re-billed on every subsequent turn.
2. **Phase 3C Full-File Audit**: Requiring Thinker to "read modified files, inspect evidence/citations/arguments/tables—never trust a summary alone" forced large file reads into Thinker's context at every Milestone Gate.
3. **Tactical Step Micromanagement**: Requiring Thinker to author "concrete executable steps" consumed high-value reasoning/output tokens on `形而下` implementation details.

At the same time, blind rubber-stamping of Executor summaries would compromise **Substantive Audit (实质考核)** and weaken v2.0's proven Persona and 2-round Debate-and-Commit governance.

## Decision

### 1. Decouple Two Orthogonal Axes
Separate **Decision Authority** (`形而上` vs. `形而下`) from **Operational Labor** (`思考` vs. `执行`) as defined in [GLOSSARY.md](../../GLOSSARY.md). Labor-intensive work that informs strategic decisions—specifically workspace reconnaissance, literature/hotspot verification, evidence compilation, and Compass file maintenance—is **Execution Labor** owned by the Executor, NOT the Thinker.

### 2. Zero-Execution Principle (Thinker)
The Thinker MUST NOT read bulky workspace files, run build/test/analysis shell commands (only `huddle` control commands), perform web/literature sweeps, or draft prose/LaTeX/code deliverables.

### 3. Conditional M0 Recon (Before Clarify & Compass)
- **Trigger**: Whenever the task involves existing workspace files (drafts, LaTeX, code, data, logs) or external literature/hotspot verification, Thinker immediately dispatches **M0 Recon** to the bound Executor before drafting Compass v1.
- **Output**: Executor returns a bounded **Situation Brief (`[RECON-BRIEF]`)** (plus optional `.professor/recon.md` for overflow detail). Thinker reads ONLY the Situation Brief, then clarifies missing strategic intent with the user and authors Compass v1.
- **Skip Condition**: For purely conceptual, self-contained tasks with no workspace files or literature sweep needed, skip M0 Recon and proceed directly to Clarify & Compass v1.

### 4. Key-File Exception + Verifiable Evidence Packet (Milestone Gate)
- Every `[MILESTONE-DELIVERY M<k>]` MUST include a **Verifiable Evidence Packet** (exact modified/created paths & diff summary, verification command/compile/test outputs, verbatim key quotes/citations/numbers, alignment check, and residual risks).
- **Key-File Exception**: At a Milestone Gate, the Thinker MAY directly read a **tiny handful of crown-jewel artifacts** (e.g., paper Abstract, core theorem/proof, main results table) when highest academic rigor requires primary-text inspection. All other artifacts (codebases, long chapters, raw logs, literature dumps) MUST be audited solely through the Evidence Packet.
- **No Rigid Mechanical Fast-Reject**: Do NOT enforce a hard/automatic rejection rule for imperfect evidence packets. Consistent with Substantive Audit over formal checkbox policing, the Thinker exercises **on-the-spot judgment** (asking for missing evidence, reading a crown-jewel file, or ruling directly).

### 5. Bidirectional Token Discipline
- **Outbound (Thinker)**: Keep v2.0's Communication Craft (distilled summary + concrete direction + **one dead-simple concrete example**), refined into a **Strategic Blueprint** (goal, strategic design/trade-offs, 1 toy example, writable scope, deliverables & pass criteria). Explicitly prohibit Thinker from writing tactical step-by-step checklists, prose drafts, LaTeX, or code.
- **Inbound (Executor)**: Impose a strict signal-density and volume discipline on every `huddle` turn reply: write bulky drafts, full tables, logs, and literature matrices to workspace files; return only compact structured summaries, file paths, and targeted verbatim excerpts in the `huddle` message so Thinker's input context stays lean across turns.

### 6. Preserve v2.0 Personas & 2-Round Debate-and-Commit
Retain all v2.0 persona pillars intact:
- **Thinker**: Academic Taste (macro direction + subfield technical hotspots), Communication Craft (distilled lead + Strategic Blueprint + 1 dead-simple example), Open-Minded Governance (substantive merit over literal adherence).
- **Executor**: Proactive & Critical Agency, Immediate High-Signal Communication, Disagree-and-Commit Discipline (2-round cap on `[DISAGREEMENT Round <1|2>/2]` -> `[FINAL RULING]`).

## Alternatives Considered

- **Pure Zero-Read Audit (Thinker Never Reads Any File)**: Rejected because high-stakes academic claims (Abstract framing, core theorem proofs, primary quantitative tables) warrant selective primary-text verification by the Thinker at minimal token cost.
- **Rigid Fast-Reject Gate for Incomplete Evidence Packets**: Rejected because mechanical rejections risk wasting an extra Thinker–Executor round-trip on minor formatting omissions and conflict with Open-Minded Substantive Governance.
- **Compress Debate Cap from 2 Rounds to 1 Round**: Rejected because 2 rounds remain essential for substantive academic pushback when Executor uncovers real evidence contradicting an initial hypothesis.
- **Stateless Re-Spawned Thinker**: Rejected because the Thinker is the user's continuous main session (ADR-0001).

## Consequences

- **Positive**: Dramatically lowers Thinker input tokens (no bulk file reads, bounded Executor replies) and output tokens (no tactical steps or drafting), while preserving—and sharpening—academic oversight via M0 Recon + Evidence Packets + selective Key-File reads.
- **Trade-off**: Relies on the Executor producing truthful, high-signal Situation Briefs and Evidence Packets; mitigated by explicit evidence-discipline guardrails in `executor-brief.md` and the Thinker's Key-File Exception + substantive questioning.
