# Peer Mode (Existing Kimi Main Agent)

Use this branch only when the user wants `agy` to collaborate with an already-running `kimi` main agent in `herdr` instead of spawning a subagent.

1. Run `huddle peers` (with `BypassSandbox: true`) to locate the target Kimi peer `<kimi-peer>` and verify its project/cwd.
2. Declare your charter once if unset: `huddle me --charter "Academic Thinker (my-office-please)"`.
3. Send the initial brief (`executor-brief.md` + Compass v1 + Writable Scope + Milestone M1) via:
   ```bash
   huddle ask <kimi-peer> --no-wait <<'EOF'
   ...
   EOF
   ```
   Include your own `huddle me` ID (`<agy-peer>`) and tell Kimi:
   - For mid-milestone **形而上** questions, call `huddle ask <agy-peer> <<'EOF' [ESCALATION] ... EOF` and wait for your `huddle reply`.
   - When finishing a milestone, reply to your original question ID with `huddle reply <qid> <<'EOF' [MILESTONE-DELIVERY M<k>] ... EOF`.
4. When `[huddle] question q... from <kimi-peer>` arrives, answer with `huddle reply q... <<'EOF' [RULING] ... updated Compass ... EOF`.
5. When `[huddle] reply from <kimi-peer>` arrives, run the Milestone Gate and send the next `huddle ask <kimi-peer> --no-wait` (`[GATE: REVISE]` or `[GATE: PASS -> M<k+1>]`).
6. Do not run `huddle close` at the end (a peer belongs to the user).
