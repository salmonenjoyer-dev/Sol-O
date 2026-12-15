# Sol-O

`register: product`

## What it is

Sol-O turns a task into a live multi-agent run. A Sun plans the work; planets, one per step including the logger and notifier system steps, research, write, check, log, and notify; and when the run requires approval, it stops at a blocking gate before anything is sent. The browser console is where that run is started, watched, inspected, and decided.

The console is one page: a top task bar for the task input, Run, example tasks, and the theme switch; a runs list on the left from `GET /runs?limit=25`; and the selected run detail on the right. The detail holds the run header, a tilted orbit band, steps and activity side by side, and the result inline below them. Step details expand inline in the steps list, and a live approval gate is the only modal. Light and dark themes follow the system setting by default, with a System / Light / Dark toggle saved in localStorage. There is no hero, no "how it works", and no footer. Below 900px the runs list becomes a drawer and the detail stacks.

## Users

- The developer or operator running Sol-O on a laptop, often while screen-sharing or demoing to someone else.
- The reviewer who needs to see what each planet did, how long it took, and what the final draft is.
- The maintainer replaying a stored run to understand a failure or an approval decision.

They work in bright offices and dim rooms, looking at one screen, with the run as the centre of attention.

## Product purpose

Make a multi-agent run legible while it is happening and trustworthy when it stops. The solar system is the model, not decoration: the Sun plans, planets are steps on tilted orbits, working planets travel with soft trails, and the alignment marks completion. The console should make the run's state, plan, activity, and outcome readable without opening developer tools, and it should keep working when the run is replayed from stored events.

## Brand

Cool graphite and Night window: the light theme is a cool grey page with dark text, the dark theme is low-chroma cool graphite around hue 268, and the orbit band stays a dark night panel in both themes through band-scoped variables. Friendly but precise. Karla carries reading and controls, IBM Plex Mono carries timestamps, step numbers, and raw output, and the palette is defined in OKLCH: cool neutrals, an amber accent, a golden Sun, and one colour per agent. Both themes are first-class; neither is pure black or white. The Sun, the orchestrator, is a glowing textured disc with granulation, sunspots, limb darkening, a glowing corona, and a live shimmer. The solar system stays the model, not decoration: an orrery on a workbench, calm to read and exact when the run moves.

## Tone

Direct and factual. Name the state, the step, and the outcome. Run states are written as words (`waiting for approval`, not `awaiting_approval`), and an approval decision is never glued onto a run state. No marketing voice inside the console, no exclamation marks, no anthropomorphic chatter. Empty states say what will appear ("The plan appears here as soon as the Sun plans the run."), not why the product is great.

## Anti-references

- Glassmorphic space dashboards: blurred panels, neon navy, floating cards, decorative glow. The Sun's corona and the completion alignment glow are purposeful, not decorative.
- Hero-first SaaS landing pages inside the tool: a headline, a subheadline, feature cards, and the product somewhere below.
- Identical card grids and nested cards.
- Gradient text, side-stripe borders, and the big-number hero-metric template.
- A dashboard that hides the live run behind chrome.
- A second status vocabulary: raw identifiers (`awaiting_approval`) or a run state concatenated with an approval decision (`needs_clarification · approved`).

## Principles

1. **The run is the page.** The top task bar, the runs list, and the selected run detail are the whole console; marketing copy does not appear at any width. The live run sits on top of the runs list, and selecting a past run replays it in the same detail view with Pause and a 1x / 2x speed control in the header. The detail reads in order: header, orbit band, steps and activity, inline result, with step details expanding in place.
2. **One state, one vocabulary.** The header state, the runs rows, the orbit caption, and the result State use the same human-readable labels (`Idle`, `Running`, `Waiting for approval`, `Complete`, `Failed`, and so on), never raw keys such as `awaiting_approval`. Step rows use one set of words: `Idle`, `Called`, `Working`, `Done`, `Failed`. An approval decision is never joined onto a run state.
3. **Approval is explicit and the only modal.** The live gate is centred over the console, marked `aria-modal`, and states "Nothing has been sent. Approving sends the stored message once. Rejecting ends this action." Focus stays on `Reject` and `Approve and send`, and Escape and outside clicks never decide or dismiss it. A replayed gate is an inline read only section with no scrim and no buttons. No other dialog appears in the console.
4. **Planets are steps.** The orbit band draws one planet per planned, system, or revision step, matching the Steps list row for row, so a checker revision can show the same agent twice under different step numbers. A failed step is marked on the planet and retries show an attempt label. The canvas is hidden from assistive technology; the Steps list is the keyboard and screen-reader equivalent and opens step details inline.
5. **Readable first.** Body and result text are 14px, raw output is 12px mono, and controls are reachable by keyboard with a visible focus outline. Below 900px primary controls and the task input reach 44px touch targets. The canvas pauses in hidden tabs and respects `prefers-reduced-motion`, and both themes follow the system by default with a System / Light / Dark switch saved in localStorage.
6. **One file, no build.** The UI stays a single static document with vanilla JavaScript, one canvas, Karla and IBM Plex Mono loaded through one Google Fonts stylesheet with system fallbacks, and no npm, bundler, or other external request.
