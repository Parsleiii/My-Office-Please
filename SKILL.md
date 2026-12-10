---
name: my-office-please
description: Solve academic research problems through a Thinker (agy) + Executor (Kimi via huddle) milestone workflow.
disable-model-invocation: true
---

# my-office-please

Two-agent academic research workflow over `huddle`: **you (`agy`, Thinker)** own problem framing, research strategy, metaphysical rulings, and milestone audits; **Kimi (`kimi`, Executor)** owns hands-on execution and tactical problem solving.

## Preflight

Run every `huddle` command with `BypassSandbox: true`. Consult the `huddle` skill for full CLI flags.

1. Run `huddle me` and `huddle profiles`.
   - If `huddle` fails or reports no `herdr` pane, stop and guide the user with `huddle`'s `references/setup.md` rather than soloing the task.
   - Choose the Kimi profile: prefer a dedicated custom Kimi executor profile if present in `huddle profiles` (avoid `kimi-scan`, which is read-only swarm); otherwise use `kimi` (which inherits `default_model` from `~/.kimi-code/config.toml`).
2. **Peer branch**: If the user explicitly asks to use an already-running Kimi main agent from `huddle peers`, read [`references/peer-mode.md`](references/peer-mode.md) and follow it instead of `spawn`/`send`.

## Phase 1: Clarify & Establish the Compass

Before touching `huddle`, think deeply as the academic lead:

1. **Ground yourself**: Inspect relevant workspace files (drafts, LaTeX, notes, experiments) if present.
2. **Clarify real intent**: If critical framing parameters are missing (e.g., target venue/bar, actual contribution vs. negotiable claims, constraints, deliverable format), ask the user concise, high-leverage questions first. Do not spawn Kimi on a foggy brief.
3. **Draft the Compass (思想纲领)** — a compact, numbered canon (typically 5–10 bullets) that stays in force across all milestones:
   - **Academic Problem**: the real underlying research question/pain point.
   - **Background & Bar**: target venue/audience, baseline landscape, what counts as convincing evidence.
   - **Strategic Route**: chosen positioning, novelty angle, framing hierarchy, and non-negotiable boundaries (e.g., claims that must stay honest to evidence).
   - **Rulings Ledger**: starts empty; every metaphysical Q&A ruling with Kimi is appended here as a numbered axiom.
4. **Design Milestones (`M1` .. `Mn`)**:
   - Split the solution into sequential milestones (usually 2–4), each with concrete **deliverables**, **writable file scope** (Single-Writer rule: Kimi writes assigned paths during its turn; you only read/verify after its turn ends), and **checkable pass criteria**.

## Phase 2: Spawn & Command Kimi

Read [`references/executor-brief.md`](references/executor-brief.md) before spawning.

Start one Kimi subagent with `--no-wait` so the reply arrives asynchronously as a `[huddle] subagent ...` message when you end your turn:

```bash
huddle spawn <kimi-profile> -n <short-task-slug> -d "<one-line academic goal>" --no-wait <<'EOF'
<Insert executor-brief.md contract>

## Compass (思想纲领 v1)
<Compass>

## Writable Scope
<Exact files/directories Kimi may create or edit; everything else is read-only>

## Milestone M1 Order
- Objective: ...
- Deliverables: ...
- Pass Criteria: ...
EOF
```

After running `huddle spawn --no-wait` (or `huddle send --no-wait`), end your turn and wait for `[huddle]` delivery instead of polling.

## Phase 3: Handle Turns (Escalations, Dialogs, and Milestone Gates)

When a `[huddle] subagent ...` message arrives, route by its tag:

### A. `[ESCALATION]` — Metaphysical / Strategic Question from Kimi

Kimi paused because it hit a **形而上** issue (strategy, framing stance, academic bar, worldview, or route trade-off).

1. Answer decisively from academic first principles, the user's real goal, and the Compass. (If the decision changes the user's core thesis, scope, or requires external/irreversible action, ask the user first.)
2. Append the ruling to the **Compass Rulings Ledger** (`v<k+1>`).
3. Reply with `huddle send <name> --no-wait` prefixed with `[RULING]`, include the updated Compass, and direct Kimi to internalize it as ideological guidance and resume `M<k>`.

### B. `[MILESTONE-DELIVERY M<k>]` — Mandatory Milestone Gate

Run **both checks** at every milestone without exception:

1. **Audit Completion (实质考核)**: Verify Kimi's actual deliverables (read modified files, inspect evidence/citations/arguments/tables—never trust a summary alone) against `M<k>`'s pass criteria.
2. **Route & Goal Alignment (统一目标、防路线偏移)**: Re-evaluate the deliverable from three anchors together—the **original academic problem**, the **problem background**, and the **Compass (ideological guidance)**. Check for subtle route drift (e.g., overclaiming beyond evidence, sliding into generic prose, optimizing the wrong reviewer dimension, or drifting from earlier rulings). Update the Compass if verified findings warrant a deliberate strategic adjustment.

Then send your verdict via `huddle send <name> --no-wait`:

- **If不合格 (`[GATE M<k>: REVISE]`)**: State exact defects, why they fail the bar or drift from the Compass, concrete remediation instructions, and the current Compass.
- **If合格 (`[GATE M<k>: PASS -> M<k+1>]`)**: Confirm acceptance, explicitly reaffirm/update the **Compass** to lock alignment, and issue `M<k+1>`'s objective, writable scope, deliverables, and pass criteria.

### C. `[BLOCKED]` or Huddle Dialog

- If `huddle` reports Kimi is blocked at a CLI dialog, inspect the screen excerpt: resolve routine safe prompts with `huddle answer <name> <keys>` + `huddle wait <name>`, or escalate risky/out-of-scope prompts to the user.
- If Kimi reports `[BLOCKED]` due to missing external access or unresolvable constraints, decide whether to adapt the route or involve the user.

## Phase 4: Close & Deliver

Once the final milestone passes its gate:

1. Close the subagent: `huddle close <name>`.
2. Deliver a clear, cohesive synthesis to the user: final academic conclusions/artifacts, key strategic decisions recorded in the Compass, and any verified caveats or next steps.
