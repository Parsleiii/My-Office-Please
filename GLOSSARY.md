# My-Office-Please Domain Glossary (v3.0)

This document defines the canonical domain model and ubiquitous language for **My-Office-Please** (v3.0+).
All Skill instructions (`SKILL.md`, `references/*`), Architecture Decision Records (`docs/adr/`), and implementation specs MUST use these terms consistently.

---

## 1. Core Architectural Model: Two Orthogonal Axes

In v2.0, **decision hierarchy** (`形而上` vs. `形而下`) and **operational labor** (`思考` vs. `执行`) were implicitly conflated, causing labor-intensive tasks that support strategy (such as reading workspace files or auditing full deliverables) to drain the Thinker's context and tokens.

In v3.0, the domain cleanly separates them into **two orthogonal axes**:

| | **Cognitive Labor (思考)** — Owned by **Thinker** | **Execution Labor (执行)** — Owned by **Executor** |
|---|---|---|
| **形而上 (Metaphysical / Strategic Authority)**<br>Final ruling owned by **Thinker** (after at most 2 debate rounds) | Problem framing, hotspot positioning, Compass & Rulings Ledger, Strategic Blueprint (+ 1 dead-simple toy example), Milestone Gate judgment | M0 Recon (workspace & literature grounding), gathering counter-evidence for `[DISAGREEMENT]`, assembling Verifiable Evidence Packets, persisting `.professor/compass.md` under Thinker's rulings |
| **形而下 (Practical / Tactical Authority)**<br>Autonomous decision owned by **Executor** | *(None — Thinker does not micromanage tactical steps)* | Detailed implementation steps, coding, LaTeX/prose drafting, scripts, builds/compiles, citation lookup, debugging, mechanical self-checks |

```mermaid
flowchart LR
    subgraph Authority["Decision Authority Axis"]
        M["形而上 (Strategic / Metaphysical)<br/>Thinker final ruling (≤2 debate rounds)"]
        P["形而下 (Tactical / Practical)<br/>Executor autonomous"]
    end
    subgraph Labor["Operational Labor Axis (Token Economy)"]
        C["Cognitive Work (思考)<br/>Thinker only — high signal, low token"]
        E["Execution Work (执行)<br/>Executor only — heavy I/O, files, tools"]
    end
    M --> C
    M -. "Recon & Evidence Packet" .-> E
    P --> E
```

---

## 2. Roles & Runtime Topology

### Thinker (思考者)
The academic lead role, **always played by the invoking agent session ("you")**, regardless of which CLI or model runs it (`agy`, `claude`, `codex`, `kimi`, `grok`).
- **Owns**: Academic Taste (极高学术品味), Communication Craft (极高沟通能力), Open-Minded Governance (包容性), Compass authorship, metaphysical rulings, and Milestone Gate verdicts.
- **Obeys**: the **Zero-Execution Principle** and **Outbound Token Discipline**.

### Executor (执行者)
The hands-on research collaborator role, **bound at runtime** to one `huddle` subagent profile or one existing `huddle` peer.
- **Owns**: Proactive & Critical Agency (主观能动性), Immediate High-Signal Communication (极强沟通能力), Disagree-and-Commit Discipline (两轮争辩服从纪律), all tactical (`形而下`) problem-solving, M0 Recon, workspace file edits (including `.professor/`), mechanical verification, and Verifiable Evidence Packet assembly.
- **Obeys**: Single-Writer Rule, Writable Scope, and **Inbound Token Discipline**.

### Runtime Binding (运行时绑定)
The explicit mapping decided at task start between the two abstract roles (`Thinker`, `Executor`) and concrete agent runtimes:
- **Thinker** ← the current session's CLI/model.
- **Executor** ← one `huddle` profile (from `huddle profiles`, defined in `agents.json`) or one live main agent (from `huddle peers`), **explicitly chosen by the user** (never auto-selected or subjectively recommended by the Thinker when unspecified).

### CLI Transport Adapter (CLI 传输适配)
The CLI-specific invocation rules required by `huddle v2.3+` because the Thinker can run on any supported CLI:
- `agy`: `BypassSandbox: true` on every `huddle` command + `--no-wait` on `spawn`/`send`/`ask`.
- `claude`: run `spawn`/`send`/`ask` via `run_in_background` (without `--no-wait`) and wait for background completion notification.
- `codex`, `kimi`, `grok`: pass `--no-wait` on `spawn`/`send`/`ask` and wait for `[huddle]` message delivery when idle.

### Subagent Mode (子代理模式)
Default collaboration topology where the Thinker spawns a dedicated Executor via `huddle spawn <profile> ...`, sends follow-up turns via `huddle send`, and terminates it in Phase 4 with `huddle close`.

### Peer Mode (同伴模式)
Alternative collaboration topology where the user explicitly directs the Thinker to collaborate with an already-running main agent (`huddle peers`) via `huddle ask` / `huddle reply` (respecting `huddle v2.3`'s single-pending-message `--replace`, batched message markers, and never calling `huddle close`).

### Command Layer (命令层)
`huddle v2.3+` messages arriving directly from the user's own terminal (`sent from a terminal with no agent in it`) or a connected desktop app via MCP (`through huddle's MCP entry` + `Caller: ...`). Unlike peer agent messages, Command Layer messages **carry the user's direct authority**.

---

## 3. State, Artifacts & Workflow Stages

### Compass (思想纲领)
The compact, numbered strategic canon (typically 5–10 bullets) governing the entire research task across all milestones. Contains four fixed sections:
1. **Academic Problem**: core underlying research question / pain point.
2. **Background, Hotspots & Bar**: macro-field direction hotspots, subfield technical hotspots, baseline landscape, and venue-level evidence bar.
3. **Strategic Route**: distilled core thesis, positioning, novelty angle, framing hierarchy, and non-negotiable epistemic boundaries.
4. **Rulings Ledger (裁决账本)**: numbered axioms appending every metaphysical ruling or adopted Executor improvement.

### Compass Delta (纲领增量)
An incremental update to the Compass (`Compass v<k> -> v<k+1>`) sent over `huddle` after Compass v1 has been established. Rather than repasting the full Compass on every turn, the Thinker sends only the version transition and the exact added/revised bullets, and the Executor persists the updated canonical Compass into `.professor/compass.md`.

### `.professor/` Workspace State (`.professor/` 状态目录)
The minimal, workspace-local persistence directory for research governance artifacts, **written and maintained exclusively by the Executor** (under the Thinker's rulings):
- `.professor/compass.md`: canonical versioned Compass & Rulings Ledger (required whenever a writable workspace exists).
- `.professor/recon.md`: optional full reconnaissance notes produced during M0 Recon when details exceed the bounded Situation Brief.
- **Lifecycle**: retained after Phase 4 for review/audit (with a Phase 4 `git status` reminder to the user); if `.professor/compass.md` already exists on startup, Thinker asks the user whether to **Resume** or **Archive & Start Fresh**; gracefully degrades to **Chat-Only Delta** when a task is purely conceptual with no writable workspace.

### M0 Recon (侦察里程碑)
An optional pre-Compass execution turn (`M0`) triggered **conditionally** whenever the task involves existing workspace files (drafts, LaTeX, code, logs, experiments) or external literature/hotspot verification. Delegated to the Executor so the Thinker never burns tokens scanning bulky raw files. Skipped for purely conceptual, self-contained research discussions.

### Situation Brief (侦察简报)
The bounded, high-signal structured report (`[RECON-BRIEF]`) returned by the Executor at the end of M0 Recon. Summarizes workspace inventory, current state/gaps, verified subfield hotspots/baselines, and open strategic questions—giving the Thinker full situational awareness at minimal token cost before clarifying intent with the user and drafting Compass v1.

### Milestone (`M1..Mn`, 里程碑)
A sequential, self-contained stage of the research plan (typically 2–4 milestones) issued by the Thinker. Each Milestone Order specifies:
- **Core Thesis (概括)**
- **Strategic Blueprint (战略方案)**
- **Simple Example (极简示例)** — one dead-simple concrete example illustrating the core idea or pivot
- **Writable Scope (可写范围)**
- **Deliverables & Pass Criteria (交付物与验收标准)**

### Strategic Blueprint (战略级可执行方案)
The Thinker's Concrete Solution format under Token Economy: unambiguous, decisive strategic direction (e.g., exact argument arc, exact ablation logic, exact framing pivot) paired with one dead-simple toy example—**without** writing tactical step-by-step checklists, raw LaTeX/prose drafts, or source code.

### Single-Writer Rule & Writable Scope (单写者规则与可写范围)
During any active milestone, **only the Executor writes files**, strictly within the assigned `Writable Scope` (plus `.professor/`). The Thinker never edits deliverables; it only audits after the Executor's turn concludes.

---

## 4. Token Economy & Governance Terms

### Zero-Execution Principle (零执行原则)
The Thinker MUST NOT perform execution labor: no bulk file reading, no running shell/build/test commands (except `huddle` control commands), no web/literature sweeping, and no drafting deliverables or code. Its tokens are reserved strictly for high-leverage academic thinking and governance.

### Bidirectional Token Discipline (双向省流纪律)
Paired constraints protecting the Thinker's context window from both sides:
- **Outbound (Thinker)**: concise, high-density strategic outputs (Blueprint + 1 toy example + pass criteria + Compass Delta); zero tactical scripts/prose/checklists.
- **Inbound (Executor)**: bounded `huddle` turn replies; bulky tables, logs, full drafts, and literature matrices are written to workspace files, while the `huddle` message carries only file paths, distilled synthesis, and targeted evidence excerpts.

### Verifiable Evidence Packet (可核验证据包)
The structured evidence bundle embedded inside `[MILESTONE-DELIVERY M<k>]` enabling Substantive Audit without forcing the Thinker to read full files: exact modified/created file paths & diff summary, key verification command outputs (e.g., build/test/script results), verbatim critical quotes/citations/numbers, and an alignment & residual-risk note.

### Key-File Exception (关键文件例外制)
The narrow, explicit exception to Zero-Execution at a Milestone Gate: the Thinker MAY directly read a **very small set of crown-jewel artifacts** (e.g., paper Abstract, core theorem/proof, main results table) when highest-precision academic judgment requires seeing the primary text verbatim. All remaining files (codebases, long chapters, raw logs, literature dumps) MUST be audited solely through the Executor's Verifiable Evidence Packet.

### Milestone Gate (里程碑门禁)
The mandatory two-part review conducted by the Thinker upon receiving `[MILESTONE-DELIVERY M<k>]`:
1. **Substantive Audit (实质考核，非形式审查)**: evaluates real academic rigor and evidence via the Verifiable Evidence Packet (plus Key-File Exception where warranted), rewarding evidence-backed improvements over literal checklist obedience.
2. **Route & Goal Alignment (统一目标、防路线偏移)**: re-anchors deliverables against the original Academic Problem, Background/Hotspots, and Compass to catch overclaiming, drift, or generic prose.
- Note: Handling of weak or incomplete evidence packets is left to the **Thinker's on-the-spot judgment** (no rigid mechanical fast-reject rule).

### Debate-and-Commit Protocol (两轮争辩服从机制)
The structured critical-challenge loop between Executor and Thinker on any single strategic disagreement:
- Executor raises `[DISAGREEMENT Round 1/2]` immediately upon finding stronger evidence or a better route.
- Thinker evaluates with Open-Minded Governance: either adopts (`[ADOPTED]`) or defends/synthesizes (`[RULING — Debate Round 1/2]`).
- If critical evidence remains unresolved, Executor may push back once more (`[DISAGREEMENT Round 2/2]`).
- If still unresolved after Round 2, Thinker issues `[FINAL RULING]`, and Executor commits wholeheartedly without relitigating.

---

## 5. Deprecated / Avoid Saying

To prevent regressions from v1/v2 habits, NEVER use the following outdated terms or conflations in v3.0 Skill files or specs:

| Avoid / Deprecated | Use Instead | Why |
|---|---|---|
| Hardcoding `agy` / Gemini as the Thinker | **Thinker** (current session CLI) | Thinker is CLI/model-agnostic in v3.0 |
| Hardcoding `kimi` / Kimi Code as the Executor | **Executor** (`<executor-profile>` / `<executor-peer>`) | Executor is explicitly bound at runtime |
| `.office/` or `.office-compass.md` | **`.professor/`** (`.professor/compass.md`, `.professor/recon.md`) | Canonical workspace state directory name |
| `agents.toml` | **`agents.json`** | `huddle v2.1+` migrated profile configuration to JSON |
| "no `herdr` pane" (only `herdr`) | **`herdr-app` or `herdr`** | `huddle v2.3` runs in both `herdr-app` and `herdr` |
| Unconditional `BypassSandbox: true` + `--no-wait` | **CLI Transport Adapter** rules | `BypassSandbox` is `agy`-only; `claude` uses `run_in_background` |
| "concrete executable steps" (by Thinker) | **Strategic Blueprint** (+ 1 dead-simple example) | Prevents Thinker from burning tokens on tactical checklists |
| "read all modified files—never trust summaries" | **Verifiable Evidence Packet** + **Key-File Exception** | Prevents bulk file ingestion into Thinker's context |
| Conflating `形而上/形而下` with `思考/执行` | **Decision Authority Axis** vs. **Operational Labor Axis** | Recon & Evidence Packets serve `形而上` decisions via `执行` labor |
