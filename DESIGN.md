# Design

`register: product`

## Scene

A developer runs and demos Sol-O on a laptop, sometimes in a bright office and sometimes in a dim room while screen-sharing. The console follows the operating system theme and defaults to Night window: a soft cool grey page with dark text in daylight and cool graphite charcoal by lamplight. The orbit band stays a dark night panel in both themes. Both themes are fully coloured, never a dark void or a pure white page.

The console is one shell: a fixed task bar across the top, a runs list on the left, and the selected run on the right. The orbit band is the single expressive surface, a tilted orbital plane across the top of the run detail with the Sun at its centre. Steps and activity sit side by side below it, and the result closes the page. Everything else supports reading and operating the run.

## Colour

All colours are OKLCH tokens. Light tokens live on `:root`; dark tokens override them on `:root[data-theme="dark"]`. Light neutrals are cool grey at hue 255 with low chroma; dark neutrals are cool graphite at hue 268 with low chroma. There are no pure black or white values. Semantic tones pair a main tone with a soft chip background. Agent colours style planets, step dots, activity dots, and legend dots. The orbit band scopes its own night palette in both themes, and the canvas reads only those scoped variables. Canvas gradients stay inside the band for the Sun corona, planet shading, alignment ray, and alignment glow.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--bg` | `oklch(0.925 0.006 255)` | `oklch(0.235 0.005 268)` | Page background and task input |
| `--panel` | `oklch(0.955 0.005 255)` | `oklch(0.275 0.005 268)` | Top bar, run row hover, active theme button, result body, gate card |
| `--rail` | `oklch(0.905 0.007 255)` | `oklch(0.215 0.005 270)` | Runs list, theme switch track, step row hover, step output, chip hover |
| `--fg` | `oklch(0.22 0.012 260)` | `oklch(0.93 0.005 268)` | Body text and default controls |
| `--fg-strong` | `oklch(0.18 0.012 260)` | `oklch(0.965 0.004 270)` | Brand, run title, headings, active row text |
| `--muted` | `oklch(0.43 0.012 260)` | `oklch(0.73 0.006 270)` | Labels, hints, secondary metadata |
| `--line` | `oklch(0.82 0.008 255)` | `oklch(0.36 0.005 268)` | Structural dividers, orbit band border, step dividers, quiet borders |
| `--line-strong` | `oklch(0.72 0.01 255)` | `oklch(0.44 0.006 268)` | Input and ghost button borders, pane header underline, gate and stored gate borders |
| `--accent` | `oklch(0.47 0.13 46)` | `oklch(0.78 0.11 62)` | Run and Approve and send fill, task focus border, skip link fill, active replay speed border |
| `--accent-hover` | `oklch(0.43 0.13 44)` | `oklch(0.84 0.1 66)` | Primary button hover and pressed fill |
| `--on-accent` | `oklch(0.975 0.004 255)` | `oklch(0.24 0.005 270)` | Primary button and skip link text |
| `--accent-text` | `oklch(0.45 0.13 45)` | `oklch(0.84 0.1 70)` | Working step status, gate kicker, active replay speed |
| `--accent-soft` | `oklch(0.90 0.03 65)` | `oklch(0.32 0.035 60)` | Text selection, current run row, ghost hover, sunmark ring, pressed controls |
| `--focus` | `oklch(0.48 0.16 45)` | `oklch(0.85 0.12 70)` | `:focus-visible` outline |
| `--success` | `oklch(0.47 0.11 150)` | `oklch(0.78 0.09 152)` | Done status, done activity text, complete tone |
| `--success-soft` | `oklch(0.90 0.03 155)` | `oklch(0.31 0.035 150)` | Complete and done state chip background |
| `--warning` | `oklch(0.45 0.10 65)` | `oklch(0.82 0.11 78)` | Waiting for approval, partial, needs clarification tones |
| `--warning-soft` | `oklch(0.90 0.035 75)` | `oklch(0.32 0.04 70)` | Waiting state chip and stored gate background |
| `--danger` | `oklch(0.47 0.16 28)` | `oklch(0.75 0.11 30)` | Failed status and activity text, gate error text, failed tone |
| `--danger-soft` | `oklch(0.90 0.03 30)` | `oklch(0.32 0.04 28)` | Failed and rejected state chip background |
| `--info` | `oklch(0.45 0.11 245)` | `oklch(0.78 0.07 235)` | Running and Called tones |
| `--info-soft` | `oklch(0.90 0.03 245)` | `oklch(0.31 0.03 240)` | Running state chip background |
| `--sun` | `oklch(0.76 0.14 72)` | `oklch(0.82 0.13 75)` | Brand sunmark |
| `--sun-core` | `oklch(0.88 0.1 82)` | `oklch(0.94 0.09 85)` | Sun highlight token (canvas uses band-scoped `--orbit-sun-core`) |
| `--scrim` | `oklch(0.22 0.015 260 / 0.55)` | `oklch(0.1 0.005 268 / 0.68)` | Live approval gate scrim and runs drawer scrim |
| `--shadow` | `oklch(0.22 0.02 260 / 0.16)` | `oklch(0.08 0.005 268 / 0.5)` | Active theme button, open runs drawer, gate card |

The orbit band scopes its own night palette on `.orbit-band`, so both themes use the same values inside it. The band sets these variables plus the dark agent colours verbatim, overriding the light `:root` agent tokens inside the band, and `readPalette()` reads the canvas palette from the band. The dark `:root` also carries `--orbit-bg`, `--orbit-line`, and `--orbit-line-strong`, which the band repeats.

| Token | Value | Use |
| --- | --- | --- |
| `--orbit-bg` | `oklch(0.25 0.005 268)` | Canvas, orbit strip, and legend background |
| `--orbit-line` | `oklch(0.37 0.005 268)` | Orbit ring stroke and strip top border |
| `--orbit-line-strong` | `oklch(0.46 0.006 270)` | Near half of each orbit ring |
| `--orbit-fg` | `oklch(0.93 0.005 268)` | Legend item text |
| `--orbit-muted` | `oklch(0.73 0.006 270)` | Caption, canvas labels, legend numbers and neutral states |
| `--orbit-success` | `oklch(0.78 0.09 152)` | Legend done state |
| `--orbit-danger` | `oklch(0.75 0.11 30)` | Legend failed state |
| `--orbit-sun` | `oklch(0.82 0.13 75)` | Canvas Sun body, corona, and alignment ray |
| `--orbit-sun-core` | `oklch(0.94 0.09 85)` | Canvas Sun core, highlights, and ray start |

The orbit band is a dark night panel in both themes, with a 1px `--line` border that becomes `--line-strong` in the light theme. In the light theme the task input and stored gate also switch to `--panel`, and example chips and the theme switch track border with `--line-strong`. The canvas always renders with the dark orbit palette.

Agent colours, one per known name plus five hash fallbacks:

| Token | Light | Dark |
| --- | --- | --- |
| `--agent-researcher` | `oklch(0.55 0.12 230)` | `oklch(0.74 0.1 225)` |
| `--agent-writer` | `oklch(0.58 0.15 42)` | `oklch(0.72 0.13 48)` |
| `--agent-checker` | `oklch(0.55 0.11 155)` | `oklch(0.74 0.1 155)` |
| `--agent-logger` | `oklch(0.5 0.12 320)` | `oklch(0.7 0.1 320)` |
| `--agent-notifier` | `oklch(0.56 0.14 8)` | `oklch(0.72 0.12 5)` |
| `--agent-alt-1` | `oklch(0.52 0.12 275)` | `oklch(0.72 0.11 275)` |
| `--agent-alt-2` | `oklch(0.56 0.1 100)` | `oklch(0.78 0.1 100)` |
| `--agent-alt-3` | `oklch(0.52 0.09 190)` | `oklch(0.75 0.09 190)` |
| `--agent-alt-4` | `oklch(0.53 0.13 350)` | `oklch(0.72 0.12 350)` |
| `--agent-alt-5` | `oklch(0.55 0.11 300)` | `oklch(0.72 0.1 300)` |

Unknown agent names are hashed to one of the five `--agent-alt-*` tokens. Selection uses `--accent-soft` with `--fg-strong` text. The live gate and the compact runs drawer use `--scrim`. The gate card, open drawer, and active theme button carry the only drop shadows; the sunmark uses a 4px ring shadow in `--accent-soft`. On the canvas, glows are limited to the Sun corona, alignment planet glow, and alignment ray.

## Type

Karla for reading and controls, IBM Plex Mono for run IDs, step numbers, timestamps, orbit attempts, orbit legend numbers, and raw output. One Google Fonts stylesheet loads Karla at 400, 500, 600, and 700 and IBM Plex Mono at 400 and 500 with `display=swap`. Fallbacks are `"Segoe UI", system-ui, -apple-system, sans-serif` for UI and `ui-monospace, "SF Mono", Menlo, monospace` for mono.

| Role | Specification |
| --- | --- |
| Body | Karla 14px / 1.55, weight 400 |
| Result body | Karla 14px / 1.65, max-width 74ch |
| Task input | Karla 14px, 16px at 600px and below |
| Brand | 19px, weight 700, letter-spacing -0.01em; 18px at 600px and below |
| Run title | 22px / 1.3, weight 700, max-width 62ch; 19px at 600px and below |
| Gate title | 21px / 1.25, weight 700 |
| Pane and stored gate headings | 15px, weight 700 |
| Rail heading | 12px, weight 700, uppercase, letter-spacing 0.09em |
| Eyebrow, examples label, gate kicker | 11px, weight 700, uppercase, letter-spacing 0.09em |
| Meta labels, tags, step fact labels, result meta labels | 10px, weight 700, uppercase, letter-spacing 0.08em |
| Primary buttons | 14px, weight 700 |
| Ghost buttons | 13px, weight 600 |
| Example chips and theme buttons | 12px, weight 600 |
| State chip | 13px, weight 600 |
| Meta values and result meta values | 13px, weight 600, tabular numerals |
| Run row task | 13px / 1.4, weight 600, clamped to two lines |
| Run row meta, hints | 12px |
| Run row time | 12px, tabular numerals |
| Step number | 11px IBM Plex Mono |
| Step agent | 14px, weight 600 |
| Step task and status | 12px; status weight 600 |
| Step detail labels | 10px, weight 700, uppercase, letter-spacing 0.08em |
| Step detail values | 13px |
| Step output label | 12px, weight 600 |
| Step output | IBM Plex Mono 12px / 1.55 |
| Orbit caption | 13px |
| Orbit labels | Karla 500 11px; attempt label IBM Plex Mono 400 10px |
| Orbit legend | Karla 12px / 1.4; number IBM Plex Mono 12px |
| Activity line | 12px / 1.5 |
| Activity time | IBM Plex Mono 10.5px, tabular numerals |
| Stored gate and approval copy | 13px / 1.6 |
| Gate preview | 13px / 1.6, UI font |
| Gate status | 13px |
| Run ID | IBM Plex Mono 11px, weight 400 |
| Empty copy | 13px / 1.55, max-width 46ch |
| Skip link | weight 700 |

Elapsed time, step counts, run row times, metadata values, result meta values, and activity times use `font-variant-numeric: tabular-nums` (`run-time`, `feed time`, `meta-value`, and result meta values set it directly). Run title, stored gate body, gate explanation, result body, and empty copy cap their measure with `ch` values.

## Shape and spacing

- Radii: `--radius-sm` 9px on ghost buttons, step toggles, step output, and skip link; `--radius` 12px on the task input, primary buttons, run rows, stored gate, and result body; `--radius-lg` 20px on the orbit band; 22px on the gate card, 18px at 600px and below; 999px pills on the theme switch, example chips, state chip, and tags.
- Dots are circles: 12px sunmark, 8px run-row dot, 8px state dot, 9px step dot, 6px activity dot, 7px legend dot. The expand caret is a 7px square with 1.5px `border-right` and `border-bottom`, rotated 45deg (225deg when expanded). Activity lines have an 8px radius.
- Focus outline is `2px solid var(--focus)` with `2px` offset on `:focus-visible`.
- Top bar padding is `12px 24px 10px` with a 9px grid gap; row gap 14px; task form gap 8px; examples row has 72px left padding and 4px 6px gap.
- Runs rail padding is `16px 12px 24px`; headings use `2px 10px 10px` padding and 10px gap; list gap 4px; run rows use `10px 10px 10px 12px` padding in a 10px plus fluid grid with 10px gap.
- Detail padding is `24px 30px 48px` with 20px gap. Steps and Activity form a two-column grid with 28px gap. Pane headers add 8px bottom padding, 6px bottom margin, and a 1px `--line-strong` underline.
- Step toggles use `12px 6px` padding in a 30px, fluid, auto grid with 10px gap; step details use `4px 8px 16px 46px` padding and 12px gap; fact grids use `repeat(auto-fit, minmax(130px, 1fr))` with 10px 18px gap.
- Activity feed max-height is 380px; lines use a 64px, 7px, fluid grid with 9px gap and `5px 6px` padding.
- Result meta uses `14px 0 12px` margins and 10px 30px gap; result body padding is `16px 18px`, max-height 440px. Step output padding is `12px 14px` with max-height 260px.
- Orbit canvas is 300px tall (250px below 900px, 220px at 600px and below), inside a 1px `--line` band (`--line-strong` in the light theme). The orbit strip below it holds the caption and legend, wraps with an 8px 20px gap, and has min-height 44px, `10px 18px 13px` padding, and a 1px `--orbit-line` top border.
- Gate card is max-width 560px, max-height `calc(100dvh - 40px)`, padding `26px 28px 22px`, gap 10px; actions use 10px gap and 10px top margin with 42px tall buttons. At 600px and below the card uses 20px padding and 18px radius.
- Dividers are 1px and appear between unlike regions, under pane headings, and between step rows. Cards use `1px solid` borders.

## Layout

One shell fills `100dvh` with `grid-template-rows: auto minmax(0, 1fr)` and `overflow: hidden`. The top bar sits above a grid of a 288px runs rail and a fluid detail pane. The runs rail and detail pane scroll independently with `overscroll-behavior: contain`; detail sections keep their height (`flex: none`) and the pane scrolls.

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ ● Sol-O  [ Give the Sun a task…                    ] [Run]  System Light  │
│                                                             Dark         │
│          Try  Plan a trip  Review code  Write a report                   │
├─────────────────┬────────────────────────────────────────────────────────┤
│ Runs   Latest 25│ Replay                                                 │
│                 │ Review this function for bugs and summarise the issues │
│ ● Review this…  │                             State     Elapsed  Steps    │
│   Running   now │                           ● Running   00:12   2 / 5     │
│ ✓ Plan a trip…  │                                                        │
│   Complete    1h│ ┌────────────────────────────────────────────────────┐ │
│ ✕ Write a report│ │            ·    ·    ●    ·    ·                   │ │
│   Failed      2d│ │        canvas orbit band, 300px tall               │ │
│                 │ └────────────────────────────────────────────────────┘ │
│                 │  orbit caption                                         │
│                 │  Steps                       Activity                 │
│                 │  01 researcher  Done         14:02 run started: …     │
│                 │  02 writer      Working      14:02 writer step 2 …    │
│                 │  Result                    [ Replay this run ]         │
│                 │  State  Duration  Checker verdict                      │
│                 │  Complete  8s  Passed                                  │
└─────────────────┴────────────────────────────────────────────────────────┘
```

- Top bar: one row with the brand, the task input and Run, and the theme switch; a second row with the example chips aligned under the task field via 72px left padding. Below 900px the rows wrap.
- Runs list: 288px rail on the left, separated by a 1px `--line` right border. The live followed run sorts first, then the rest by `created_at` descending.
- Detail: run header, orbit band, optional stored gate, Steps and Activity panes side by side, Result. Sections are separated by a 20px gap.
- Between 900px and 1099.98px: runs rail narrows to 252px, detail padding becomes 22px, and the two panes stack into one column.
- Below 900px: the shell becomes a flowing page (`height: auto`, `min-height: 100dvh`, `overflow: visible`). The top bar is sticky at top with z-index 20 and wraps in this order: Runs button, brand, theme switch, task form, examples. The runs list becomes a fixed off-canvas drawer at the left edge with width `min(86vw, 320px)`, z-index 30, a 1px `--line-strong` right border, and `8px 0 30px var(--shadow)`. It rests at `translateX(-102%)` and opens to `translateX(0)` over 220ms with `var(--ease)`. A fixed scrim at z-index 25 covers the page behind it. The Close button appears and the Latest 25 hint hides. Opening the drawer focuses the first run row, or the Close button when empty, and makes the top bar, detail, and skip link inert. Escape, the Close button, the scrim, and selecting a run close it; selecting returns focus to the Runs button when the drawer was open. The detail flows in one column with `20px 16px 40px` padding and 18px gap, the run head stacks, readouts align left, panes stack with 24px gap, the orbit canvas is 250px tall, and primary, ghost, chip, theme, and gate buttons get min-height 44px beside a 44px task input.
- At 600px and below: top bar padding is `8px 14px`, the brand is 18px, the task input is 16px, the run title is 19px, the orbit canvas is 220px, the activity feed max-height is 320px, run rows use `12px 10px` padding, the gate actions stretch buttons with `flex: 1 1 auto`, and step detail left padding drops to 12px.
- Stacking order: sticky top bar 20, drawer scrim 25, drawer 30, skip link 40, live approval gate 60. The skip link is fixed at `top: -80px`, moves to `top: 12px` on focus, and sits at z-index 40.
- No page-level horizontal scroll at any width.

## Components

### Top bar

A two-row header on `--panel` with a 1px `--line` bottom border. The brand is a 12px `--sun` circle with a 4px `--accent-soft` ring and the `Sol-O` wordmark. The task form has `role="search"` and label `Start a run`; the input placeholder is `Give the Sun a task…`. Submitting posts to `/orchestrate`, disables Run while the request is in flight, and starts following the returned run. The three example chip buttons (`Plan a trip`, `Review code`, `Write a report`) only fill the task input and focus it; they do not submit. A skip link reads `Skip to run detail` and targets `#detail`. The drawer toggle button reads `Runs` and is shown only below 900px. A screen-reader label `Task` names the input.

### Runs list

The aside is labelled by the `Runs` heading, with a `Latest 25` hint and a `Close` button with `aria-label="Close runs list"` shown only in the drawer. Rows come from `GET /runs?limit=25`, refreshed on start, on terminal and pending-approval events, and on a 60000ms timer. Empty copy: `No runs yet. Start one above and it appears here.`

Each run row is a button with an 8px tone dot, a two-line task clamped from the full task or `Untitled run`, a sentence-case state label, and a relative time (`now`, `m`, `h`, or `d`) whose title is the local `MM-DD HH:MM` stamp. The button's accessible label reads the task, state, and start time. The current run row uses `--accent-soft` and a `--line-strong` border with `aria-current="true"`. Selecting the currently followed run resumes live when viewing a replay; selecting any other run replays its stored events. State updates also sync into the row for the followed run.

### Run header

The left side holds an eyebrow (`No run selected`, `Live run`, or `Replay`), the run task title (`Start a run` before any run, `Untitled run` when a run id has no task), and a `Run` label with the run id in IBM Plex Mono, hidden when no run id exists. The id wraps and breaks anywhere.

The right side holds three readouts:

- `State`: a pill with an 8px dot and tone background showing human words in sentence case: `Idle`, `Loading`, `Planning`, `Running`, `Waiting for approval`, `Complete`, `Partial`, `Needs clarification`, `Rejected`, `Failed`, or `Stopped`. Internal names are never shown; for example `orchestrating` and `working` both read `Running`, and `awaiting_approval` reads `Waiting for approval`. The state text is a polite status region and is only rewritten when the label changes. While an approval is pending the label stays `Waiting for approval`.
- `Elapsed`: `mm:ss`, or `h:mm:ss` once hours exist, starting at `00:00`. Live non-terminal runs tick once per second. During replay it reads from stored event timestamps, so pausing freezes the clock. Terminal runs show the stored duration.
- `Steps`: `completed / total` for the planned, system, and revision rows.

During replay, a `Pause`/`Resume` control and a `1x`/`2x` speed toggle appear below the readouts. The speed button shows `aria-pressed="true"` at `2x` and its label reads `Replay speed 1x` or `Replay speed 2x`. Both are hidden outside replay.

### Orbit band

A rounded band holds the `aria-hidden="true"` canvas and an orbit strip with the caption paragraph and legend. The section is labelled `Orbit view`. The canvas draws at device pixel ratio capped at 2. The frame loop runs while the band is visible and the tab is in the foreground, pausing through `visibilitychange` when `document.hidden` and through an `IntersectionObserver` on the band when it leaves the viewport; reduced motion draws once per change. Resize, theme change, and font load request a redraw.

- Canvas geometry: outer ring radius is `max(52, w * 0.41)`, so the rings span 82% of band width; inner ring radius is `min(outerRx - 4, 74 * scale)`, and rings interpolate evenly between them. Ring count is the larger of 3, the planned step count, and the highest orbit index plus one. New planets take an orbit index and start at golden-angle positions (`-Math.PI / 2 + index * 2.399963`). Tilt is `-0.13` radians and flattening starts at `0.4`, capped down to between `0.04` and `0.4` so the outer ellipse keeps a 20px vertical margin inside the band. The Sun sits at horizontal centre and `0.47` of the height with radius `26 * scale`. Scene scale clamps from `0.05` to `1` so aligned planets clear the minimum gap target.
- Sun: a textured `--orbit-sun` disc cached per radius and theme, holding two seeded granulation variants of 110 to 260 cells and 5 sunspots with penumbra and umbra each, clipped to the disc. The variants cross-fade with `mix = 0.5 - 0.5 * cos(now * TAU / SUN_BOIL_MS)` where `SUN_BOIL_MS = 6000` ms, and the texture rotates at `now * 0.000045` radians. A radial limb darkening gradient shades the edge toward darker `--orbit-sun` with hue shifted -28, an `--orbit-sun-core` highlight lights the core, and a 1.2px edge stroke finishes the disc. Event flares on `agent_called` and `agent_working` spawn a `SUN_FLARE_MS = 700` ms flare aimed at that planet: a bright arc on the Sun rim and a tapered tongue in the Sun gradient with a `sin(PI * t)` envelope. Active flares sum into a boost capped at 1.8 that drives the corona and core flare strength.
- Corona: two radial gradients in `--orbit-sun-core` and `--orbit-sun`. The outer gradient reaches `3.2 * R` scaled by breathing and `1 + 0.06 * flare`; the tight gradient reaches `R * (1.45 + 0.28 * flare)` scaled by breathing. Base strength is 0.42 for the outer gradient and 0.52 for the tight inner stop, both scaled by `1 + 0.65 * flare`. Breathing scales the corona by `1 + 0.04 * sin(now * TAU / 4000) + 0.022 * sin(now * TAU / 7000 + 1.3)` and its alpha by `1 + 0.11 * sin(now * TAU / 4000 + 0.8) + 0.07 * sin(now * TAU / 7000 + 2.2)`. The Sun core radius is `R * (0.5 + 0.14 * flare)`. There is no outer ring around the Sun.
- Rings: 1px ellipses in `--orbit-line`, with a stronger `--orbit-line-strong` stroke over the near half from `0.06 * PI` to `0.94 * PI`. Ring centres and radii are snapped to the device pixel grid.
- Planets: textured cached sprites padded 1.55 times the disc radius, keyed by agent, size, and theme. Base radius is 13px for researcher, 12px writer, 11px checker, 10px logger and notifier, and 11px for hash fallbacks. Researcher is gas with nine bands and a storm, writer is rocky with mottle and seven craters, checker is icy with pale caps and swirls, logger is dusty with mottle, bands, 40 dots, and three craters, notifier is ringed with a ring system and seven bands, and hash fallbacks mix mottle, bands, and craters from a seeded hash. Each sprite has radial base shading, a Sun-facing light direction, a terminator gradient into the dark side, a lit glow, and a rim brighter on the Sun-facing edge. Depth scales each disc by `0.86 + 0.16 * depth`, and planets sort by vertical position so nearer discs draw in front. Axial spin wraps a horizontally tiling texture clipped to the disc: planets start at a seeded angle and advance by `TAU / SPIN_SECONDS[agent]` per second, with periods of 9s researcher, 7s writer, 11s checker, 13s logger, and 8s notifier, and 6 to 14s for hashed fallbacks; spin eases to 0 with `SPIN_SPRING_OMEGA = 9` (about 500ms) through gather and sweep, then resumes during fade. Idle orbits drift at `idleAngularSpeed = (TAU / (IDLE_ORBIT_MS / 1000)) * (innerRx / rx)^1.5` with `IDLE_ORBIT_MS = 90000` ms, so the innermost ring takes about 90s and outer rings slower. A working planet targets `WORK_ANGLE_SPEED = 0.16` rad/s and every planet blends its angular speed toward its target with `speedBlend = 1 - exp(-dt / SPEED_SMOOTH_TAU)` where `SPEED_SMOOTH_TAU = 0.18` s (about 600ms). After an alignment the drift dissolves in over `ALIGN_DRIFT_DISSOLVE_MS = 60000` ms with a smoothstep ramp from 0 to full idle speed. Working planets show a 1.5px ring 5px outside the disc at 0.35 alpha and a trail of 12 fading strokes at 0.3 alpha. Failed planets get a 2px cross in `--orbit-bg`; skipped placeholders dim to 0.34 alpha.
- Labels: non-terminal runs draw `NN agent · status` in Karla 500 11px `--orbit-muted`, with `attempt N` in IBM Plex Mono 400 10px below when a retry count is above one. Labels stay 8px from canvas edges and test candidate positions stacked 4px apart to avoid the Sun (`sunRadius + 10 * scale`), planets (`size + 6 * scale` when working, `size + 2 * scale` otherwise), other labels with 2px padding, and each other. Labels hide during gather, sweep, and fade and never draw on finished runs; see Legend.
- Alignment: when a run completes as complete (`all_done` with `complete`, or an approved decision that restores `complete`, including replay playback), the conjunction sweep begins. The shared angle sits near the right-hand major-axis end (0 radians), chosen by searching -10 to +10 degrees in 1 degree steps and maximizing the minimum gap between adjacent planets sorted by orbit index and step, including each planet's full glow radius (`size + 9 * scale` plus half its 1.4px stroke). The minimum gap target is 18px at band widths of 1090px and above, 10px at 340px and below, and linear between. Only two or more planets search; a single planet uses 0. In the gather phase planets sorted by orbit index and step glide along their own rings to that angle with a spring (`ALIGN_SPRING_OMEGA = 3`), each delayed by `index * ALIGN_STAGGER_MS` where `ALIGN_STAGGER_MS = 150` ms, while spin eases to 0 with `SPIN_SPRING_OMEGA = 9` (resuming during fade). Gather finishes when every planet settles within 0.006 rad and 0.02 rad/s; then planets snap to the shared angle and the sweep starts. Angular drift stays at 0 through gather, sweep, and fade.
- Sweep and fade: `ALIGN_SWEEP_MS = 900` ms sweeps a beam from the Sun to the outermost occupied ring at the shared angle, extended `min(26, length * 0.14)` along the same line, with an `easeInOut` front drawn as layered 13px, 5px, and 1.6px Sun-gradient strokes and a glowing tip while it travels. Starting the sweep spawns a `SUN_FLARE_MS = 700` ms Sun flare aimed at the outermost planet; as the beam front passes each planet, that planet flashes with a 150ms smooth rise and ease-in-out decay over `ALIGN_FLASH_MS = 750` ms, swelling via `easeOutCubic` over the same 750ms, and brightening its disc and glow halo (`size * (2.7 + swell * 0.7)`) and ring (`size + (5 + lit * 4 + swell * 8) * scale`, 1.4px stroke with a 0.8px minimum). Reaching the farthest planet spawns a Sun flare aimed there. A fade phase of `ALIGN_FADE_MS = 900` ms holds planets at the shared angle while the beam fades out with `easeInOut`; when it ends, alignment clears, drift ramps in over `ALIGN_DRIFT_DISSOLVE_MS = 60000` ms with a smoothstep curve, and finished runs with rows show the legend. The ray runs from the Sun to the outermost occupied ring at the shared angle and extends `min(26, length * 0.14)` further along the same line.
- Caption: starts as `Idle. Give the Sun a task above, or pick a past run to replay.`; with a run it shows `Ready for a task.` or the current run detail (or sentence-case state when there is no detail). It shares the orbit strip with the legend.
- Interaction: hovering a planet switches the pointer cursor; clicking a planet opens that step's inline details, focuses its step row, and scrolls it into view (`nearest`, smooth unless reduced motion). The Steps list is the keyboard and screen-reader equivalent.

### Legend

An HTML legend row sits in the orbit strip below the canvas, next to the caption. It is `aria-hidden="true"`, empty while hidden, and shown only for a terminal run whose roster has rows; finished runs therefore show the legend and never canvas labels. Each item shows a 7px dot in the step's agent colour, a two-digit sequence number in IBM Plex Mono 12px `--orbit-muted`, the agent name, and the lowercase status word. Done states prefix `✓ ` and use `--orbit-success`; failed states prefix `✕ ` and use `--orbit-danger`; other states use `--orbit-muted`. Items use Karla 12px / 1.4 in `--orbit-fg` with 7px inner gap, no wrapping, and a 6px 22px gap between items. The legend clears its markup when hidden.

### Steps

The left pane is headed `Steps` with the hint `N of M done` when rows exist. Each row is a full-width button with a padded two-digit sequence number, a 9px agent-colour dot, the agent name, a task summary (the stored task or the role word), a status word (`Idle`, `Called`, `Working`, `Done`, `Failed`) in its tone colour, and a caret. Statuses share the same words in the orbit and step detail. A retry or revision that arrives with a new step number gets its own row; system and revision steps are added from agent status events.

Clicking a row toggles an inline detail region (Enter and Space work because it is a native button, `aria-expanded` tracks the state, and `aria-controls` points at the detail). Only one step is open at a time. Details show Role (`Research`, `Draft`, `Review`, `Log`, `Notify`, or `Agent`), Status, Duration, Task, and `Output`. Duration comes from the event's `duration_seconds` or is computed from called and done timestamps to one decimal place; active rows show `In progress` and others without a duration show `Not recorded`. Output loads `run.outputs` from `GET /runs/{run_id}` matched by step and agent (falling back to the first output for the agent) and renders pretty JSON with a 2-space indent; the output `<pre>` has max-height 260px, tabindex 0, and a loading text `Loading step details…`. Fallback texts cover a step error, still running, not started, a saved summary, and `No stored output for this step yet. It appears once the logger saves the run.`

Empty copy: `The plan appears here as soon as the Sun plans the run.` When records exist without a plan: `Waiting for the Sun's plan.` Rendered rows renumber `seq` from 1 after sorting by step number, so duplicate agents on revision steps are distinct.

### Activity

The right pane is headed `Activity` with the fixed hint `Last 40 events`. The feed is a `role="log"` with `aria-live="polite"`, `aria-relevant="additions"`, `aria-atomic="false"`, `tabindex="0"`, and max-height 380px (320px at 600px and below). Lines cap at 40; new lines append at the bottom and autoscroll.

Each line has a local `HH:MM:SS` timestamp in 10.5px tabular mono, a 6px dot coloured by the event's agent token or `--muted`, and a plain-language summary. Summaries include `Run started: <task>`, `Plan ready: <agents>`, `agent step N called`, `agent step N working`, `agent step N done in Ns`, `agent step N failed: <error_type>`, `agent requested <tool>`, `<tool> ok` or `<tool> failed` with `, trimmed` when truncated, `Web search: N results`, `Web search failed: <reason>`, `Approval required`, `Approval requested`, `agent step N needs a revision`, `Message approved`, `Message rejected`, `<State> in Ns`, `Run failed at <agent>: <error_type>`, `Stopped: <reason>`, `Run saved`, `Run could not be saved`, `Waiting for approval`, `Message sent`, `Message not sent`, `Message failed: <reason>`, `Run queued`, `Decision sent: approve`, `Decision sent: reject`, and `Something went wrong`. Unknown events fall back to a JSON snippet up to 90 characters.

Failed lines (`fail` or `error` in the event name, or `tool_done` with `ok: false`) colour the text in `--danger`; done lines (`agent_done`, or `all_done` whose summary starts with `Complete`) colour the text in `--success`. Dots use the agent colour, and no row gets a fill. Empty copy: `Activity appears here when a run starts.`

### Result

A full-width section headed `Result`, with a `Replay this run` ghost button that appears when a run id exists and either a result status is recorded or the mode is replay. The metadata row has three items: `State`, `Duration`, and `Checker verdict`; each reads `Not yet` until known. Duration is the stored seconds with an `s` suffix, state is the human sentence-case state, and verdict replaces underscores with spaces and sentence-cases the first letter.

The body is a 16px 18px panel with 1px `--line`, 12px radius, 14px/1.65 text, max-width 74ch, max-height 440px, `white-space: pre-wrap`, and `tabindex="0"`. Empty copy: `The result appears here when the run finishes.` While loading it reads `Loading the saved result…`. By terminal state it shows:

- `complete`: saved final draft or the last writer draft, else `The run completed, but no draft was stored.`
- `partial`: saved draft or last writer draft (or `(no draft)`), followed by `Checker issues:` and bulleted problem, optional location, and optional suggestion lines.
- `needs clarification`: the last clarification, stop reason, or run data message, else `The agent needs more information.`, followed by `Draft so far:` and any writer draft.
- `rejected`: `Rejected. Nothing was sent.`, followed by `Draft (not sent):` and any draft.
- `failed`: `error_type`, `at <failed_at>`, and message joined by ` · `, or `Run failed.`
- anything else: `The run ended as <state>.`

Selecting a past run replays stored events from `GET /runs/{run_id}/events`. Replay gaps are clamped to 0 through 1500ms and divided by the 1x or 2x rate. Pause preserves the remaining gap; changing speed rescales it to keep wall-clock position. Replay controls hide when the stored events finish.

### Approval gate

The live gate is the one modal. A fixed overlay at z-index 60 centres a card over the `--scrim` scrim. The card is a `role="dialog"` with `aria-modal="true"`, `aria-labelledby="gate-title"`, and `aria-describedby="gate-explain"`, 1px `--line-strong` border, 22px radius (18px at 600px and below), `--panel` background, and `0 26px 70px var(--shadow)` shadow.

- Content: kicker `Approval gate`, heading `Approval required`, explanation `Nothing has been sent. Approving sends the stored message once. Rejecting ends this action.`, the stored message preview in a wrapping `<pre>` (falling back to `Pending action <id>`), a status line, and two buttons: quiet `Reject` and solid `--accent` `Approve and send`.
- Behaviour: opening sets the shell and skip link inert, adds `gate-open` to lock body scroll, and focuses Approve and send. Tab and Shift+Tab cycle only between the two buttons; Escape is prevented and does nothing; clicking the scrim refocuses Approve and send. Closing restores focus to the previous element when still visible, otherwise to the task input. The stored pending action is also restored from `GET /pending` on boot and when the SSE stream opens, and the run behind a restored gate is hydrated from its stored events.
- Decisions: buttons post to `/pending/{id}/approve` or `/pending/{id}/reject`, set `aria-disabled="true"` while in flight, and show `Sending your decision…`. A successful decision closes the gate immediately. `not_found`, `conflict`, and `execution_failed` errors also close the gate and surface the error in run state; other errors stay in the gate status line in `--danger` so the action can be retried. Approving a complete run triggers the orbit alignment.

The replayed gate is a plain panel between the orbit band and the panes, shown only during replay when the run has a pending action and never with a scrim or buttons. It uses `--warning-soft` background, 1px `--line-strong` border, 12px radius, and `16px 18px` padding. Its heading is `Stored approval request` with a `Read only` tag, the copy `Nothing has been sent. This stored gate is read only and offers no decision.`, and the stored preview in a scrollable `<pre>` with max-height 190px and `tabindex="0"`. When hidden it is removed from the flow with the `hidden` attribute.

### Theme toggle

A pill group labelled `Color theme` with three buttons: `System`, `Light`, and `Dark`. The active choice carries `aria-pressed="true"`, `--panel` background, `--fg-strong` text, and a `0 1px 2px var(--shadow)` shadow; inactive buttons are `--muted` and hover to `--fg`. The choice persists in `localStorage` under `sol-o-theme`; blocked storage fails silently. `System` resolves through `prefers-color-scheme` and follows live OS changes without a reload. An inline script in the head resolves the stored choice and sets `data-theme` on the root before the stylesheet paints, so the correct theme is present on first paint. Selecting a theme also re-reads the canvas palette colours from computed styles.

## Motion

- Colour and border feedback on primary, ghost, chip, run row, and step toggle controls is 160ms using `--ease: cubic-bezier(0.22, 1, 0.36, 1)`. The caret rotates over 160ms. The pressed primary button darkens with `filter: brightness(0.94)` rather than moving.
- The runs drawer slides over 220ms with `var(--ease)`.
- Text, rows, status labels, gate visibility, and result text swap immediately with no enter animation.
- Canvas motion runs while the band is visible and the tab is in the foreground: Sun granulation cross-fade and corona breathing, event flares, planet axial spin and Kepler-like idle drift, working speed blend (trail and working ring), and the conjunction-sweep alignment. The frame loop pauses when `document.hidden` and when an `IntersectionObserver` reports the band out of view; `prefers-reduced-motion: reduce` stops it after drawing each change. Resize, theme change, and font load request a redraw.
- Planet axial spin advances each planet by `TAU / SPIN_SECONDS[agent]` per second: 9s researcher, 7s writer, 11s checker, 13s logger, 8s notifier, and 6 to 14s for hashed fallbacks. Idle drift follows `(TAU / 90) * (innerRx / rx)^1.5` with `IDLE_ORBIT_MS = 90000` ms, so the innermost ring takes about 90s and outer rings slower. Working planets blend toward `WORK_ANGLE_SPEED = 0.16` rad/s with `speedBlend = 1 - exp(-dt / SPEED_SMOOTH_TAU)` where `SPEED_SMOOTH_TAU = 0.18` s (about 600ms), and after alignment the idle drift dissolves in over `ALIGN_DRIFT_DISSOLVE_MS = 60000` ms with a smoothstep ramp. `agent_called` and `agent_working` spawn a `SUN_FLARE_MS = 700` ms Sun flare aimed at that planet with a sine envelope; active flares sum into a boost capped at 1.8.
- The conjunction-sweep alignment runs in gather, sweep, and fade: spin eases to 0 for gather and sweep with `SPIN_SPRING_OMEGA = 9` (about 500ms) and resumes during fade, planets glide to the shared angle on a spring (`ALIGN_SPRING_OMEGA = 3`) staggered by `ALIGN_STAGGER_MS = 150` ms per planet sorted by orbit index and step, and gather waits until every planet settles within 0.006 rad and 0.02 rad/s. A 900ms `ALIGN_SWEEP_MS` beam then sweeps from the Sun to the outermost ring, spawning Sun flares at the outermost and farthest planets and flashing each planet for `ALIGN_FLASH_MS = 750` ms (150ms rise) as the beam passes. A 900ms `ALIGN_FADE_MS` fade releases into the 60s `ALIGN_DRIFT_DISSOLVE_MS` drift dissolve. Labels hide from gather through fade; finished runs with rows show the legend instead of canvas labels.
- Replay timing follows the stored event timestamps with each gap capped at 1500ms, scaled by `1x` or `2x`; pausing freezes both event playback and the elapsed readout.
- `prefers-reduced-motion: reduce` sets all animation and transition durations to 0.001ms and disables smooth scrolling in CSS. In JS it stops planet axial spin and angular drift, Sun granulation cross-fade and corona breathing, clears event flares, omits trails, and still draws the working ring without motion. Completion alignment snaps planets straight to the shared angle with the planet glow, alignment ray, and Sun flare held static at full strength, with no motion phase. Live labels stay visible; finished runs with rows show the legend. The elapsed timer still updates and replay timing still runs. Access to results, replay controls, and approval buttons is never delayed.

## Bans

- Pure black or white; every colour is an OKLCH token for both themes.
- Glassmorphism, `backdrop-filter`, gradient text, side-stripe borders, hero-metric tiles, identical card grids, and nested cards.
- Glows anywhere outside the canvas Sun corona and alignment glow (planet alignment halo and alignment ray); the sunmark ring counts as a ring, not a glow.
- Em dashes in copy.
- Network requests beyond the single Google Fonts stylesheet; the favicon is a `data:,` URI.
- Any modal other than the live approval gate, and any desktop side drawer; step details expand inline and the runs list is off-canvas only below 900px.
- Ambient canvas motion beyond the Sun granulation cross-fade and corona breathing, event flares, planet axial spin, Kepler-like idle drift and working speed blend, and the conjunction-sweep alignment; orbit rings stay still.
- Raw run-state identifiers in labels, captions, or meta, and an approval decision concatenated onto a run state.
- A marketing hero inside the console.
