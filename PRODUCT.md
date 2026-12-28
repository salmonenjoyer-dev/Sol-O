# Sol-O

`register: product`

## What it is

Sol-O turns a task into a live multi-agent run. A Sun plans the work; planets, one per step including the logger and notifier system steps, research, write, check, log, and notify; and when the run requires approval, it stops at a blocking gate before anything is sent. The browser console is where that run is started, watched, inspected, and decided.

The console is one page. A pixel-art sky on top holds the task field, the run title and state, the Sun, and one planet per step. Below it are the runs list from `GET /runs?limit=25`, the selected run, and the activity log. The start screen offers three example tasks. The theme follows the system until the theme button is used, and the choice is saved in localStorage. Below 900px the planets form a vertical row, runs move into a drawer, and activity is not shown.

## Users

- The developer or operator running Sol-O on a laptop, often while screen-sharing or demoing to someone else.
- The reviewer who needs to see what each planet did, how long it took, and what the final draft is.
- The maintainer replaying a stored run to understand a failure or an approval decision.

They work in bright offices and dim rooms, looking at one screen, with the run as the centre of attention.

## Product purpose

Make a multi-agent run legible while it is happening and trustworthy when it stops. The solar system is the model, not decoration: the Sun plans, planets are steps, finished planets move into line, and a beam of light shows how far the run has come. The console should make the run's state, plan, activity and outcome readable without developer tools, and it should show the same story when a stored run is opened or replayed.

## Brand

Pixel art in a blue night sky, with a plain reading area below. Jersey 15 carries titles and run states; Atkinson Hyperlegible Next carries everything else. Sun yellow marks the main action and the working step, and each agent has one colour. Both themes are first-class and share the same sky. The look is defined in the Figma file "Sol-O console redesign" and described in `DESIGN.md`.

## Tone

Direct, plain and short. Name the state, the step and the outcome in full sentences ("The checker asked for one fix, so the writer tried again."). When something fails, say what to do next. No marketing voice, no exclamation marks. Never say a message was sent when it was a dry run or when the events do not show it.

## Anti-references

- Glassmorphic space dashboards: blurred panels, neon, floating cards, decorative glow.
- Hero-first SaaS landing pages inside the tool: a headline, a subheadline, feature cards, and the product somewhere below.
- Identical card grids and nested cards.
- Gradient text, side-stripe borders, and the big-number hero-metric template.
- A dashboard that hides the live run behind chrome.
- A second status vocabulary: raw identifiers (`awaiting_approval`) or a run state concatenated with an approval decision (`needs_clarification · approved`).

## Principles

1. **The run is the page.** The sky, the runs list, the selected run and the activity log are the whole console. Selecting a stored run opens its result; Replay run plays its events again with Pause and a 1x / 2x speed control.
2. **One state, one vocabulary.** The header and the runs list use the same labels (`Running`, `Waiting for approval`, `Complete`, `Partly done`, `Needs your input`, `Rejected`, `Failed`), never raw keys such as `awaiting_approval`. An approval decision is never joined onto a run state.
3. **Approval is explicit and the only modal.** The live gate sits over the console, is marked `aria-modal`, and states "Nothing has been sent. Approving sends the stored message once. Rejecting ends this action." Focus stays on `Reject` and `Approve and send`, and Escape and outside clicks never decide or dismiss it. A replayed gate is read-only text with no scrim and no buttons. No other dialog appears in the console.
4. **Planets are steps.** The stage draws one planet per planned, system or revision step, so a revision can show the same agent twice. The canvas is hidden from assistive technology; the labels under the planets are buttons that open step details.
5. **Readable first.** Body text is 16px and result text is 18px. Controls are at least 44px high and reachable by keyboard with a visible focus outline. The canvas rests when nothing moves and respects `prefers-reduced-motion`.
6. **One file, no build.** The UI stays a single static document with vanilla JavaScript and one canvas. Its only external request is one Google Fonts stylesheet, with system fallbacks.
