# Peer Mode — Existing Main Agent

Use only when the user explicitly selects one active peer from `huddle peers`. Verify its name, project/cwd, and charter before binding. Follow `huddle`'s async and message-layer rules (`--no-wait` / `run_in_background`, single pending message per peer, `--replace` when intentionally superseding).

## Lifecycle Differences from Subagent Mode

1. **Charter**: After `SKILL.md`'s identity gate, if your charter is unset, run `huddle me --charter "Academic Thinker (my-office-please)"` once (preserving your existing name and `--doing`).
2. **First dispatch** (M0 or M1): Send `references/executor-brief.md`, your own `huddle me` ID (`<thinker-peer>`), and the order via `huddle ask <executor-peer>`. Instruct the peer to:
   - return `[RECON-BRIEF]`, `[MILESTONE-DELIVERY M<k>]`, or `[BLOCKED]` with `huddle reply <qid>` on your open question;
   - initiate mid-milestone `[ESCALATION]` or `[DISAGREEMENT Round <1|2>/2]` with `huddle ask <thinker-peer>` and wait for your `huddle reply`.
3. **Ongoing turns**: Answer peer-initiated escalations/disagreements with `huddle reply <qid>`. Send milestone revisions (`REVISE`) and next milestone orders (`PASS`) with a new `huddle ask <executor-peer>`. Send the full Compass only at M1 dispatch and Compass Deltas thereafter.
4. **Dialogs & Completion**: The user handles the peer's own terminal permission dialogs in `herdr-app`/`herdr`. **Never run `huddle close`** — the peer belongs to the user. After final PASS, optionally send a brief completion notice via `huddle tell <executor-peer>` so the peer clears its `--doing ""`, then proceed to `SKILL.md` Phase 4.
