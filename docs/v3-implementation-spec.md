# My-Office-Please v3.0 Implementation & Acceptance Specification

> **Purpose**: Authoritative blueprint for the implementing Agent to refactor the **My-Office-Please** Skill from v2.0 to v3.0, and the exact verification contract for subsequent acceptance review.
> **Canonical Vocabulary**: Strictly follow [GLOSSARY.md](../GLOSSARY.md) (especially Section 5: Deprecated / Avoid Saying).
> **Architectural Rationale**: Grounded in [ADR-0001](adr/0001-role-runtime-decoupling-and-explicit-binding.md) through [ADR-0004](adr/0004-huddle-v2-3-full-adaptation.md).

---

## 1. Scope & Target File Topology

### Files to Modify (Skill Runtime Surface)
| File | Role at Runtime | Target Size / Meta-Token Budget |
|---|---|---|
| `SKILL.md` | Always loaded into **Thinker** context on invocation | **Ultra-lean: ≤ 160 lines** (dense, scannable, zero fluff, zero v1 legacy text) |
| `references/executor-brief.md` | Read by Thinker right before spawning/messaging Executor; pasted into initial Executor prompt | **Concise contract: ≤ 110 lines** |
| `references/peer-mode.md` | Loaded **only** when user selects Peer Mode | **Focused guide: ≤ 60 lines** |

### Files NOT to Load at Skill Runtime (Human / Maintainer Docs)
- `GLOSSARY.md`
- `docs/adr/*`
- `docs/v3-implementation-spec.md`

> **Meta-Token Rule**: `SKILL.md` MUST NEVER instruct the Thinker to read `GLOSSARY.md`, `docs/adr/*`, `docs/v3-implementation-spec.md`, or full `huddle/SKILL.md` during normal execution. Only consult `huddle`'s `references/setup.md` when preflight detects a broken/missing `huddle` setup.

---

## 2. Frontmatter & Non-Negotiable v2.0 Invariants

### 2.1 `SKILL.md` Frontmatter
```yaml
---
name: my-office-please
description: Solve academic research problems through a model-agnostic, token-efficient Thinker + Executor milestone workflow over huddle v2.3+.
disable-model-invocation: true
---
```
- Preserve `name: my-office-please` and `disable-model-invocation: true`.
- Remove all hardcoded model/CLI names (`agy`, `Gemini`, `Kimi`) from the description and body prose.

### 2.2 Preserved v2.0 Personas & Governance (MUST NOT Regress)
1. **Thinker Persona (`SKILL.md`)**:
   - **Academic Taste (极高学术品味)**: Macro-level awareness of discipline direction hotspots + precise mastery of subfield technical hotspots (methods, mechanisms, baselines, active debates)—verified via Executor recon/evidence rather than stale assumptions.
   - **Communication Craft (极高沟通能力)**: Lead every opinion, ruling, or review with a **distilled high-level summary**; deliver a **Strategic Blueprint** (concrete, unambiguous direction—never vague advice, yet never tactical code/drafts/checklists); always accompany a solution or its pivotal step with **one dead-simple concrete example** so intent is immediately graspable by both user and Executor.
   - **Open-Minded Governance (包容性)**: Judge substance over checkbox compliance; adopt genuinely stronger evidence or plans from Executor openly and revise Compass/milestones accordingly.
2. **Executor Persona (`references/executor-brief.md`)**:
   - **Proactive & Critical Agency (主观能动性)**: Grasp the metaphysical spirit behind Compass first, then critically test the Thinker's blueprint against real literature, drafts, code, and data.
   - **Immediate, High-Signal Communication (极强沟通能力)**: Halt immediately upon detecting substantive conflict or a materially superior evidence-backed route, raising `[DISAGREEMENT Round <1|2>/2]` with concise summary, concrete evidence, and counter-proposal.
   - **Disagree-and-Commit Discipline (纪律性)**: Strictly cap debate on any single disagreement at **2 rounds** (`Round 1/2`, then `Round 2/2`). Upon `[FINAL RULING]`, defer to Thinker, persist the updated Compass, and execute wholeheartedly without relitigating.
3. **Two Orthogonal Axes (New v3.0 Core Frame)**:
   - **Decision Authority Axis**: `形而上` (Thinker final ruling, ≤ 2 debate rounds) vs. `形而下` (Executor autonomous).
   - **Operational Labor Axis (Token Economy)**: `思考` (Thinker only) vs. `执行` (Executor only — including M0 Recon, reading bulky files, compiling/running commands, drafting, maintaining `.professor/`, and assembling Verifiable Evidence Packets).

---

## 3. `huddle v2.3+` Adaptation Requirements

Drop all `huddle v1.x` compatibility branches. Embed the following rules cleanly in `SKILL.md` (and Peer specifics in `references/peer-mode.md`).

### 3.1 Multi-CLI Transport Adapter (Compact Table in `SKILL.md`)
Because the Thinker may run inside any `huddle`-supported CLI, every `huddle` invocation follows the host CLI's transport rules:

| Host Thinker CLI | Sandbox / Tool Setting | Async Pattern for `spawn`, `send`, `ask` | Waiting Behavior |
|---|---|---|---|
| `agy` (Antigravity CLI) | Set `BypassSandbox: true` on **every** `huddle` command | Pass `--no-wait` | End turn; wait for `[huddle]` delivery |
| `claude` (Claude Code) | Normal Bash tool | Run with `run_in_background` (**do not** pass `--no-wait`) | Wait for background task completion notification (do not poll empty output file) |
| `codex`, `kimi`, `grok` | Normal shell (huddle relay handles sandbox) | Pass `--no-wait` | End turn; wait for `[huddle]` delivery when idle |

### 3.2 Mandatory Identity & Presence Preflight (`huddle v2.3` Breaking Change)
1. Run `huddle me`, `huddle ls`, `huddle profiles` (and `huddle peers` when checking live agents).
   - If `huddle` is missing, errors, cannot tell which agent you are (not running inside `herdr-app` or `herdr`), or reports a setup/legacy `agents.toml` problem: **stop** and direct the user to run `huddle doctor` and follow `huddle`'s `references/setup.md` rather than soloing the task.
2. **Mandatory Name & `--doing` Gate**: `huddle v2.3` refuses the first `tell`, `ask`, or `spawn` until `--name` and `--doing` are set (and forbids renaming while subagents are alive):
   - If `huddle me` shows the default `<project>-<cli>` name **and** `huddle ls` shows no live subagents, set a short role name + current activity:
     `huddle me --name <short-thinker-name> --doing "Preflight & binding executor"` (e.g., `office-thinker` or `<project>-thinker`).
   - If a custom name is already set (or live subagents exist), keep the existing name and set `--doing`:
     `huddle me --doing "Preflight & binding executor"`.
3. **Live Phase Progress**:
   - Update `huddle me --doing "<current phase>"` at major transitions (e.g., `"M0 Recon"`, `"Clarifying & drafting Compass"`, `"M1 executing"`, `"Gate M1 audit"`).
   - Clear with `huddle me --doing ""` when finishing Phase 4.
   - Instruct Executor (`references/executor-brief.md`) to update its own `huddle me --doing "M<k>: <short task>"` while working so the user watching `herdr-app`/`herdr` sees live progress.

### 3.3 Explicit Runtime Executor Binding (No Auto-Recommendation)
1. **If the user named an Executor** (a profile name from `agents.json` / `huddle profiles`, or an existing peer name from `huddle peers`): verify it exists and bind it.
2. **If the user did NOT name an Executor**: list the available `huddle profiles` (with their `use` descriptions verbatim) and active `huddle peers` (with name/CLI/project/charter, if any), and ask the user to explicitly pick one (Subagent profile or Peer)—**do not make a subjective recommendation or apply a silent default**.
3. **Capability Mismatch Guard Only**: Do not hardcode `kimi-scan` or model-specific defaults as prose rules, except noting a **concrete capability warning** only if the user chooses a mismatched profile (e.g., choosing a read-only profile such as `kimi-scan` for a task requiring file writes, or noting quota-intensive profiles like `agy-boost`/`agy-swarm` only if relevant from `huddle profiles`'s `use` description).
4. **Peer Branch**: If the user selects an existing main agent from `huddle peers`, read `references/peer-mode.md` and use Peer Mode instead of `spawn`/`send`/`close`.

### 3.4 `huddle v2.3` Peer Mode & Message Layer (`references/peer-mode.md`)
Must cover all v2.3 semantics:
- **Charter**: Declare once if unset alongside `--name`/`--doing`: `huddle me --charter "Academic Thinker (my-office-please)"`.
- **Single-Pending-Message Queue (`--replace`)**: Only one message waits per peer at a time. Calling `huddle ask` or `huddle tell` while one is pending shows it and sends nothing. Pass `--replace` right after `ask`/`tell` (`huddle ask --replace <peer> ...`) only when intentionally superseding an undelivered prompt (a replaced question receives no reply).
- **Batched Queued Delivery**: Multiple messages waiting while Thinker is busy arrive together in one prompt; line 1 names the marker line separating each message. Parse and route every message cleanly.
- **Origin & Authority Discrimination**:
  - **Colleague / Peer agent** (`[huddle] question q… from <peer> (<CLI>, <cwd>) through huddle's command line.` or `… through huddle's relay.`): colleague request, NOT user authorization. Answer via `huddle reply q…`, and escalate destructive/outward-facing/scope-changing requests to the user.
  - **Command Layer** (`… sent from a terminal with no agent in it.` OR `[huddle] message m-… through huddle's MCP entry.` with `Caller: …`): carries **direct user authority** (e.g., user terminal, ChatGPT/Claude Desktop). Honor as user direction and reply to questions with `huddle reply`.
- **Lifecycle**: Never run `huddle close` on a peer (it belongs to the user). Clear own `--doing ""` at Phase 4.

---

## 4. End-to-End Workflow & State Machine

```mermaid
stateDiagram-v2
    [*] --> Preflight: Invoke /my-office-please
    Preflight --> BindExecutor: huddle me (--name/--doing) + profiles/peers
    BindExecutor --> M0_Recon: Workspace files or external literature involved
    BindExecutor --> Phase1_ClarifyCompass: Purely conceptual / self-contained task
    M0_Recon --> Phase1_ClarifyCompass: Receive [RECON-BRIEF] (incl. .professor/ check)
    Phase1_ClarifyCompass --> Phase2_DispatchM1: User clarifies (+ Resume/Archive if .professor/ exists)
    Phase2_DispatchM1 --> Phase3_ActiveLoop: Spawn (if skipped M0) or Send M1 + Compass v1
    Phase3_ActiveLoop --> Phase3_ActiveLoop: [ESCALATION] / [DISAGREEMENT ≤2] / [GATE: REVISE] / [GATE: PASS -> M<k+1>] / [BLOCKED]
    Phase3_ActiveLoop --> Phase4_CloseDeliver: [GATE M<n>: PASS — COMPLETE]
    Phase4_CloseDeliver --> [*]: huddle close (subagent only) + --doing "" + Synthesis + git status note
```

### Phase 0: Preflight, Explicit Binding & Conditional M0 Recon
1. Execute Preflight (Section 3.2) and Explicit Executor Binding (Section 3.3).
2. Read `references/executor-brief.md` right before the first message to Executor (and `references/peer-mode.md` if Peer Mode).
3. **Zero-Execution Rule**: Thinker MUST NOT read workspace files, run non-`huddle` shell commands, or search the web itself.
4. **Decide M0 Recon**:
   - **Run M0 Recon** if the task touches existing workspace files (drafts, LaTeX, code, notes, data, logs) OR requires verifying recent subfield hotspots/literature.
     - Spawn Executor (or `huddle ask` in Peer Mode) with `executor-brief.md` + `[RECON ORDER M0]` (read-only except optionally writing `.professor/recon.md` if detailed notes overflow).
     - Direct Executor to:
       1. Check whether `.professor/compass.md` already exists (report existence + brief summary of version/topic/last ruling—do NOT overwrite it).
       2. Inventory relevant workspace files, drafts, code, and experiment state.
       3. Verify recent subfield technical hotspots & baseline landscape relevant to the prompt.
       4. Return a **bounded `[RECON-BRIEF]`** (target ≤ 120 lines; write overflow detail to `.professor/recon.md` and cite its path).
     - End turn (or wait on `run_in_background` for `claude`) until `[RECON-BRIEF]` arrives.
   - **Skip M0 Recon** if the task is purely conceptual and self-contained.

### Phase 1: Clarify Intent & Establish Compass v1 (or Resume)
1. Ground yourself solely from the user's prompt + `[RECON-BRIEF]` (if M0 ran).
2. **Existing `.professor/compass.md` Handling**:
   - If `[RECON-BRIEF]` reports an existing `.professor/compass.md`, ask the user whether to **Resume** from it or **Archive & Start Fresh** (if Resuming, Thinker may read `.professor/compass.md` under Key-File Exception or rely on its summary; if Starting Fresh, instruct Executor in Phase 2 to archive prior `.professor/` file(s) under `.professor/archive/<YYYYMMDD-HHMMSS>/` before writing `Compass v1`).
   - If M0 was skipped and a writable workspace exists, instruct Executor in M1 to pause with `[ESCALATION]` rather than silently overwriting a pre-existing `.professor/compass.md`.
   - If purely conceptual with no writable workspace, operate in **Chat-Only Compass Delta** mode (no `.professor/` files).
3. **Clarify Missing Strategic Intent**: Ask the user concise, high-leverage questions if critical framing parameters are missing (venue/bar, core vs. negotiable claims, constraints, deliverable format) — combine with the Resume/Archive question when both apply so the user is interrupted at most once.
4. **Author Compass v1 (5–10 numbered bullets)**:
   - Academic Problem
   - Background, Hotspots & Bar (macro direction + subfield technical hotspots)
   - Strategic Route (core thesis, positioning, novelty angle, framing hierarchy, epistemic boundaries)
   - Rulings Ledger (starts empty on fresh start, or carries forward axioms on Resume)
5. **Design Sequential Milestones (`M1..Mn`, usually 2–4)**:
   - Each milestone uses **Outbound Token Discipline**: Core Thesis (概括), **Strategic Blueprint** (no tactical step-by-step lists, prose drafts, or code), **Simple Example** (one dead-simple concrete example), **Writable Scope** (Single-Writer rule; `.professor/` is implicitly included when workspace persistence is active), Deliverables, and Pass Criteria.

### Phase 2: Dispatch M1
- **If M0 already ran (Subagent Mode)**: Reuse the **same live Executor subagent** via `huddle send <name>` (preserving M0 context—do NOT spawn a duplicate subagent). Send full **Compass v1** (directing Executor to persist it to `.professor/compass.md` when workspace exists) + **Milestone M1 Order**.
- **If M0 was skipped (Subagent Mode)**: Spawn Executor now via `huddle spawn <profile> -n <slug> -d "<goal>"` with `executor-brief.md` + **Compass v1** + **Milestone M1 Order**.
- **Peer Mode**: Send via `huddle ask <peer>` per `references/peer-mode.md`.
- Update `huddle me --doing "M1 executing"` and wait asynchronously per CLI Transport Adapter.

### Phase 3: Handle Turns (Turn Routing)
Route incoming `[huddle]` messages cleanly (parsing batched messages by marker line and honoring Command Layer authority per Section 3.4):

- **A. `[ESCALATION]`** (Metaphysical/Strategic question, or pre-existing `.professor/compass.md` pause):
  1. Decide decisively with a distilled summary, strategic guidance, and a simple illustrating example when helpful (ask user first if core thesis/scope changes or external/irreversible action is needed).
  2. Prepare **Compass Delta** (`Compass v<k> -> v<k+1>: +Ruling #<r> ...`).
  3. Reply with `[RULING]` + **Compass Delta** (directing Executor to update `.professor/compass.md` and resume `M<k>`). Do NOT repaste the full Compass.
- **B. `[DISAGREEMENT Round <1|2>/2]`** (Critical pushback or better proposal):
  1. Evaluate with genuine Open-Minded Governance (substantive merit over literal adherence).
  2. **If better (or partially better)**: Adopt openly; reply with `[ADOPTED]` + distilled summary + revised Strategic Blueprint (and simple example if approach changed) + **Compass Delta** (`v<k> -> v<k+1>`).
  3. **If standing by route or synthesizing**:
     - **Round 1/2**: Reply with `[RULING — Debate Round 1/2]` + distilled reasoning + simple clarifying example; allow one final pushback if critical evidence remains unresolved.
     - **Round 2/2**: Issue `[FINAL RULING]` + distilled decision + Strategic Blueprint + simple example if needed + **Compass Delta** (`v<k> -> v<k+1>`). Executor commits and executes.
- **C. `[MILESTONE-DELIVERY M<k>]`** (Mandatory Milestone Gate):
  1. **Audit via Verifiable Evidence Packet + Key-File Exception**:
     - Inspect the Executor's Verifiable Evidence Packet (paths/diff summary, verification outputs, verbatim key excerpts/citations/numbers, Compass version echo).
     - **Key-File Exception**: Thinker MAY directly read a tiny handful of crown-jewel artifacts (e.g., Abstract, core theorem/proof, main results table) when primary-text inspection is essential; MUST NOT bulk-read codebases, long chapters, raw logs, or literature dumps.
     - **Thinker Discretion**: Do NOT enforce a mechanical fast-reject rule for imperfect evidence packets; judge on the spot whether to request targeted evidence, inspect a crown-jewel file, or rule directly.
  2. **Run Both Substantive Checks**:
     - **Substantive Audit (实质考核，非形式审查)**: Verify real academic rigor & evidence against `M<k>`'s true goal and pass criteria; accept evidence-backed improvements over literal obedience and record them in a Compass Delta.
     - **Route & Goal Alignment (统一目标、防路线偏移)**: Re-anchor against original Academic Problem, Hotspots, and Compass to catch overclaiming, drift, or generic prose.
  3. **Send Verdict**:
     - **Revise (`[GATE M<k>: REVISE]`)**: Distilled verdict + exact substantive defects/drift + strategic remediation + 1 simple example + Compass Delta (only if Compass changed; otherwise reaffirm `Compass v<n>`).
     - **Pass (`[GATE M<k>: PASS -> M<k+1>]`)**: Confirm acceptance + reaffirm `Compass v<n>` (or send Compass Delta `v<n> -> v<n+1>`) + issue `M<k+1>` Order (Core Thesis, Strategic Blueprint, 1 simple example, Writable Scope, Deliverables, Pass Criteria).
     - **Final Pass (`[GATE M<n>: PASS — COMPLETE]`)**: Proceed to Phase 4.
- **D. `[BLOCKED]` or Huddle Dialog (Exit Code 5 / Blocked Prompt)**:
  - Inspect dialog excerpt: resolve routine safe prompts via `huddle answer <name> <keys>` + `huddle wait <name>`; escalate risky/out-of-scope prompts to the user.
  - On `[BLOCKED]` from Executor: adapt the strategic route or involve the user.

### Phase 4: Close & Deliver
1. **Subagent Mode**: Close the subagent via `huddle close <name>`. **Peer Mode**: Do NOT close the peer (send final acknowledgment only if needed).
2. Clear presence status: `huddle me --doing ""`.
3. **Executive Synthesis to User** (Thinker NEVER rewrites full deliverables):
   - Lead with a distilled executive conclusion.
   - List final deliverable file paths (plus a simple illustrative example of the core framing/solution if helpful).
   - Summarize key strategic rulings & adopted Executor improvements (referencing `.professor/compass.md` if persisted).
   - Note verified caveats / next steps.
   - **Git Hygiene Reminder**: Whenever `.professor/` was created/updated in the workspace, explicitly remind the user that `.professor/compass.md` (and `.professor/recon.md` if present) remain in the workspace so they can check `git status` (never modify `.gitignore` silently).

---

## 5. Protocol Schemas (Must Match Across `SKILL.md`, `executor-brief.md`, `peer-mode.md`)

### 5.1 Executor Inbound Token Discipline (Embedded in `references/executor-brief.md`)
- Every final turn message enters the **Thinker's context permanently** and is re-billed on every future turn.
- **Rule**: Write bulky drafts, full tables, logs, scripts, and literature matrices to workspace files (or `.professor/recon.md` during M0). In the `huddle` turn reply, return ONLY compact high-signal summaries, exact file paths, and targeted verbatim excerpts.

### 5.2 Executor Turn Output Headers (Exactly One per Turn)
1. **`[RECON-BRIEF]`** (M0 Recon only — target concise, bounded):
   - `Existing .professor/compass.md`: None | Present (`<version>`, `<1-line topic/last ruling>`)
   - `Workspace Inventory`: key files/structure relevant to the task
   - `Current State & Gaps`: verified facts from workspace
   - `Hotspots & Baselines`: verified subfield technical hotspots/baselines
   - `Open Strategic Questions`: ambiguities Thinker should clarify with user
   - `Extended Notes Path`: `.professor/recon.md` (only if overflow written)
2. **`[ESCALATION]`**:
   - `Current Milestone`: `M<k>` | `Pre-M1`
   - `Compass Version`: `v<n>` (or `Unset`)
   - `Question (形而上)`: concise strategic/worldview/route question (or pre-existing `.professor/compass.md` collision)
   - `Context & Evidence`: concrete observations
   - `Candidate Options`: 2–3 concrete stances & trade-offs
   - `Work Completed So Far`: preserved paths/progress
3. **`[DISAGREEMENT Round <1|2>/2]`**:
   - `Current Milestone`: `M<k>`
   - `Compass Version`: `v<n>`
   - `Spirit Understood`: concise reading of Thinker's intent
   - `Point of Disagreement`: exact conflict with current blueprint
   - `Academic Evidence`: concrete literature, data, or workspace findings
   - `Proposed Alternative`: superior option and why it serves the Compass better
   - `Work Completed So Far`: preserved paths/progress
4. **`[MILESTONE-DELIVERY M<k>]`**:
   - `Compass Version`: `v<n>` (confirming `.professor/compass.md` synced, or Chat-Only)
   - `Deliverables & Paths`: exact files created/edited
   - `Verifiable Evidence Packet`:
     - Diff / Change Summary (compact per-file summary)
     - Verification Outputs (verbatim snippet of compile/test/script/citation checks run)
     - Key Excerpts (verbatim critical claims, numbers, citations, or core formulas—bounded)
     - Crown-Jewel Files (optional 1–3 high-leverage files flagged if Thinker wishes to inspect via Key-File Exception)
   - `Alignment Check`: how this honors `M<k>` & Compass (including evidence-backed adaptations)
   - `Tactical Decisions Made (形而下)`: key practical choices resolved autonomously
   - `Residual Risks / Open Notes`: items warranting Thinker scrutiny
5. **`[BLOCKED]`**:
   - `Current Milestone`: `M<k>`
   - `Blocker`: exact error or missing access
   - `Needed to Unblock`: what Thinker or user must provide

---

## 6. Verifiable Acceptance Checklist (验收清单)

The implementing Agent MUST verify every item below before handoff, and the accepting Agent will audit against every item strictly:

### Role & Runtime Decoupling (ADR-0001)
- [ ] **AC-01**: Zero hardcoded `agy`/Gemini as Thinker or `kimi`/Kimi as Executor in `SKILL.md`, `references/executor-brief.md`, and `references/peer-mode.md` (CLI names appear **only** inside the CLI Transport Adapter or profile-mismatch examples).
- [ ] **AC-02**: Current session ("you") is always Thinker; runtime binds exactly ONE Executor (profile or peer).
- [ ] **AC-03**: When user does not specify an Executor, Thinker lists `huddle profiles` (and `huddle peers`) verbatim and asks the user to choose explicitly—with **no subjective auto-recommendation** and no hidden default.

### Token Economy & Two Orthogonal Axes (ADR-0002)
- [ ] **AC-04**: `SKILL.md` explicitly distinguishes the **Decision Authority Axis** (`形而上`/`形而下`) from the **Operational Labor Axis** (`思考`/`执行`) and enforces the **Zero-Execution Principle** for Thinker.
- [ ] **AC-05**: **Conditional M0 Recon** is implemented: triggers before Clarify & Compass v1 whenever workspace files or external literature/hotspots are involved; skipped for purely conceptual self-contained tasks; Subagent Mode reuses the same live Executor from M0 into M1 via `huddle send`.
- [ ] **AC-06**: **Bidirectional Token Discipline** is enforced:
  - Thinker outputs Strategic Blueprint + 1 dead-simple example + Pass Criteria (explicitly prohibited from writing tactical step-by-step checklists, prose drafts, LaTeX, or code).
  - Executor (`executor-brief.md`) writes bulky outputs to workspace files and bounds `huddle` turn replies to high-signal summaries, paths, and targeted excerpts.
- [ ] **AC-07**: **Verifiable Evidence Packet + Key-File Exception** replaces v2.0's "read all modified files": Thinker audits via Evidence Packet, may directly read only a tiny set of crown-jewel artifacts (e.g., Abstract, core proof, main results table), and exercises **on-the-spot discretion** (no rigid mechanical fast-reject rule).
- [ ] **AC-08**: All v2.0 Personas (Thinker: 学术品味 / 极高沟通能力含极简示例 / 包容性; Executor: 主观能动性 / 极强沟通能力 / 2 轮争辩服从纪律) and the 2-round `[DISAGREEMENT Round <1|2>/2]` -> `[FINAL RULING]` protocol are fully preserved.

### `.professor/` State Persistence & Compass Delta (ADR-0003)
- [ ] **AC-09**: Workspace state uses **`.professor/`** (`.professor/compass.md` and optional `.professor/recon.md`), NEVER `.office/`.
- [ ] **AC-10**: Only the **Executor** writes/updates `.professor/compass.md` and `.professor/recon.md` (preserving Zero-Execution + Single-Writer).
- [ ] **AC-11**: Full **Compass v1** is sent once; all subsequent updates send **Compass Delta** (`v<k> -> v<k+1>`) only, and Executor echoes `Compass Version: v<n>` to confirm sync.
- [ ] **AC-12**: Startup checks for pre-existing `.professor/compass.md` (via M0 Recon, or `[ESCALATION]` guard if M0 skipped) and asks user **Resume** vs. **Archive & Start Fresh**; purely conceptual tasks without a writable workspace degrade cleanly to **Chat-Only Compass Delta**.
- [ ] **AC-13**: `.professor/` is retained after Phase 4, `.gitignore` is never silently edited, and Phase 4 explicitly reminds the user to check `git status`.

### `huddle v2.3+` Adaptation & Meta-Token Budget (ADR-0004)
- [ ] **AC-14**: Drops v1 compatibility; references `herdr-app` / `herdr`, `agents.json`, `huddle doctor`, and `huddle`'s `references/setup.md` on preflight failure.
- [ ] **AC-15**: Implements mandatory `huddle me --name <name> --doing "<phase>"` preflight gate (preserving custom name or when live subagents exist), updates `--doing` across phases, clears with `huddle me --doing ""` on Phase 4, and instructs Executor to update its own `huddle me --doing`.
- [ ] **AC-16**: Implements the **Multi-CLI Transport Adapter** accurately for `agy` (`BypassSandbox: true` + `--no-wait`), `claude` (`run_in_background`, no `--no-wait`), and `codex`/`kimi`/`grok` (`--no-wait`).
- [ ] **AC-17**: Upgrades `references/peer-mode.md` fully for v2.3: `--charter`, single-pending-message `--replace`, batched queued message marker parsing, colleague vs. Command Layer (terminal / Desktop MCP) authority distinction, and never calling `huddle close` on a peer.
- [ ] **AC-18**: Handles `huddle` blocked dialogs (`huddle answer` + `huddle wait`, exit code 5) and `[BLOCKED]` cleanly.
- [ ] **AC-19**: **Meta-Token Budget**: `SKILL.md` stays ultra-lean (≤ 160 lines), `references/executor-brief.md` ≤ 110 lines, `references/peer-mode.md` ≤ 60 lines, and `SKILL.md` NEVER instructs the Thinker to read `GLOSSARY.md`, `docs/*`, or full `huddle/SKILL.md` during normal execution.
- [ ] **AC-20**: Protocol tags (`[RECON ORDER M0]`, `[RECON-BRIEF]`, `[ESCALATION]`, `[DISAGREEMENT Round <1|2>/2]`, `[RULING]`, `[ADOPTED]`, `[RULING — Debate Round 1/2]`, `[FINAL RULING]`, `[MILESTONE-DELIVERY M<k>]`, `[GATE M<k>: REVISE]`, `[GATE M<k>: PASS -> M<k+1>]`, `[GATE M<n>: PASS — COMPLETE]`, `[BLOCKED]`) are 100% consistent across `SKILL.md`, `references/executor-brief.md`, and `references/peer-mode.md`.
