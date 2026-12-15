# Console v3: plan and design brief

Status: shipped as version B (Warm studio) with grafts from A and C, approved by the owner on 2026-12-15.

## Outcome

- Arena: three DeepSeek V4.1 Flash builders (via `omp`, max thinking), nine chunked read-only reviewers, then one merge worker. Version B won; C gave the run header readouts and numbered planet labels, A gave the hairline orbit and label collision avoidance. 24 reviewer findings were confirmed by Claude and fixed.
- Owner review round: textured, glowing Sun; per-agent planet textures with Sun-facing shading; no warm wash; cool graphite dark theme; "Night window" light theme (cool grey page, orbit band stays dark); planets align by travelling along their own rings with at least an 18px gap; finished runs show a legend row under the orbit instead of canvas labels.
- These later decisions supersede decision 8's colour wording and the brief's "Directions" section below.
Roles: Claude (Opus) plans and reviews only. Workers write the code.

## Decisions from the grilling (2026-12-15)

| # | Decision | Answer |
|---|---|---|
| 1 | What's wrong today | Too dark and empty, orbit picture feels gimmicky as drawn, layout is confusing (two rails, pop-ups, bottom bar) |
| 2 | Swarm style | Arena: 3 workers each build a complete UI, Claude picks a base and grafts in the best parts of the others |
| 3 | Workers | DeepSeek V4.1 Flash through `omp`, `--thinking max` (OpenCode CLI is blocked: the API balance is empty). Sonnet subagent if a worker runs past 20 minutes |
| 4 | Locked rules | Kept: one file, no build, same events and routes, no backend change, approval gate stays blocking |
| 5 | Design skill | impeccable (shape, then critique and audit) |
| 6 | Scope | Full rethink |
| 7 | Orbit | Stays big, redesigned |
| 8 | Theme | Light and dark, follows the system setting, with a toggle |
| 9 | Layout | Runs list on the left, selected run detail on the right |
| 10 | Orbit placement | Wide band across the top of the run detail; steps and result below |
| 11 | Orbit look | Tilted 3D-ish orbital plane: ellipses with depth, moving planets, soft trails |
| 12 | Variety | Each worker takes its own visual direction (colour, type) inside the same layout and rules |
| 13 | New run | Task box always visible across the top, example tasks under it |
| 14 | Mobile | Works but not fancy: laptop first; below ~900px the runs list folds into a drawer and everything stacks |
| 15 | Docs | Rewrite PRODUCT.md (brand, principles, anti-references) and DESIGN.md after the winner is picked |
| 16 | Landing | Screenshots of all 3 plus the pick go to the owner first; no commit or PR until approved |

## Design brief (for all three workers)

**Scene.** A developer runs and demos Sol-O on a laptop, sometimes in a bright office, sometimes in a dim room while screen-sharing. The UI follows the OS theme. Both themes must feel full and alive, not like a dark void.

**Layout (desktop, ≥ 1100px).**

```text
┌───────────────────────────────────────────────────────────────────────┐
│ Sol-O   [ Give the Sun a task…                          ] [Run]   ◐   │
│         Plan a trip · Review code · Write a report                    │
├──────────────┬────────────────────────────────────────────────────────┤
│ Runs         │  Run title / task            State · duration · id     │
│ ● Running    │ ┌────────────────────────────────────────────────────┐ │
│   task…  2m  │ │      tilted orbital plane: Sun + one planet per    │ │
│ ✓ Complete   │ │      step, live motion, alignment on completion    │ │
│   task…  1h  │ └────────────────────────────────────────────────────┘ │
│ ✕ Failed     │  Steps (one row per step)  │  Activity (live log)      │
│   …          │  01 Researcher   Done      │  14:02 researcher called  │
│              │  02 Writer       Working   │  …                        │
│              │  Result: final draft, verdict, duration, Replay        │
└──────────────┴────────────────────────────────────────────────────────┘
```

- **Top bar:** wordmark, the task input with Run, example tasks, and a theme toggle (system / light / dark, saved in localStorage).
- **Runs list (left):** from `GET /runs?limit=25`. Each row shows a state dot, the task (truncated), and a relative time. The live run sits on top. Selecting a past run loads it from `GET /runs/{id}` and `GET /runs/{id}/events` and replays it. Replay pause and speed controls go in the run header.
- **Run detail (right):** a header (task, state label, duration, run id), the orbit band, then steps and activity side by side, then the result. Step rows open the step details inline (expand in place). There are no side drawers or pop-ups.
- **Empty state:** with no run selected, the orbit band shows an idle Sun and the text says what to do next.
- **Below ~900px:** the runs list becomes a drawer behind a button, and the sections stack. 44px touch targets. No horizontal scroll.

**Orbit band.** Canvas, about 280–360px tall. The Sun sits at the centre. There is one tilted elliptical orbit per step, including system and revision steps. Planets are the agent colour, and each planet's depth sets its size and draw order. Soft motion trails appear only while a step is active. Failed steps get a clear mark, and retries show an attempt label. Completion triggers the alignment: planets line up, hold, and release. The band is decorative to assistive tech, and the Steps list is the accessible equivalent. It pauses when the tab is hidden. With `prefers-reduced-motion` it shows static positions.

**Must keep (behaviour).**
- Every event name and field the current UI reads, with the same meanings: SSE `/stream` with `Last-Event-ID` and reconnect, the 40-line activity cap, and an append-only `aria-live` log.
- Run states written as human words (`Waiting for approval`, not `awaiting_approval`). An approval decision is never joined onto the state.
- **Approval gate:** the one allowed modal. Centred, blocking, `aria-modal`, and focus stays on its two controls. Escape and outside clicks do nothing. Copy: "Nothing has been sent. Approving sends the stored message once. Rejecting ends this action." A replayed gate is read-only, with no buttons and no scrim.
- Keyboard: every control is reachable, focus is visible, step rows respond to Enter and Space, and contrast is WCAG AA in both themes.
- One file, vanilla JS, one canvas, at most one Google Fonts stylesheet with a system fallback. No other network requests.

**Bans (impeccable).** Glassmorphism, gradient text, side-stripe borders, hero-metric tiles, identical card grids, nested cards, em dashes in copy, and pure `#000`/`#fff`. Use OKLCH colours.

**Directions (one per worker).**
- **A: Observatory.** Cool paper-white light theme and deep ink dark theme. Precise, technical type. The orbit is drawn like a fine instrument.
- **B: Warm studio.** Warm cream light theme and warm charcoal dark theme. Humanist sans. A softer and friendlier orbit with fuller colour.
- **C: Mission control.** High-contrast neutrals, one bold signal colour, dense data typography. The orbit reads like telemetry.

## Process

1. Worktrees `../sol-o-v3-a`, `-b`, `-c` from HEAD, each on branch `console-v3/<letter>`.
2. One `omp -p --model deepseek-v4.1-flash --thinking max` run per worktree, in the background, each with this brief and its direction. No time limit: the owner removed the 20-minute cap and the Sonnet fallback (2026-12-15).
3. **Chunked review swarm** (owner asked for more parallel workers, 2026-12-15): 3 read-only DeepSeek reviewers per version, run in parallel (9 total). Each takes one chunk: behaviour parity, JS correctness, or design and accessibility. Fixes then go out the same way: one fixer per version, given only the findings Claude confirmed.
   **Review (Claude):** check against the must-keep list, grep for the bans, check event names against `src/events.rs`, and drive each version against the fake provider (a live run, a replay, the gate, both themes, narrow width). Capture screenshots.
4. Pick a base, then one worker run grafts in the best parts of the others. Review again.
5. Send the owner screenshots of all three and the result. On approval: rewrite PRODUCT.md and DESIGN.md, run `cargo test`, then branch, commit and PR.
