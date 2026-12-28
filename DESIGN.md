# Design

`register: product`

Source of truth for the look: the Figma file "Sol-O console redesign" (11 screens and a component page). `web/index.html` implements it with vanilla JavaScript, CSS and one canvas. Token names in CSS match the variable names in Figma.

## Scene

A developer runs and demos Sol-O on a laptop, often while sharing the screen. The top 540px is a pixel-art night sky: a large Sun on the left edge and one planet per step to its right. A finished planet moves into line with the Sun, and a beam of light reaches it. Below the sky is a plain reading area with three columns: runs, the selected run, and activity.

The sky stays blue in both themes. Only the reading area changes between light and dark.

## Colour

Light tokens live on `:root`; dark tokens override them on `:root[data-theme="dark"]`.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--sky` | `#114084` | `#0e2a57` | Stage background |
| `--sky-far`, `--sky-near` | `#184c98`, `#2159a8` | `#13356b`, `#1a427f` | Pixel clouds |
| `--star` | `#ffffff` | `#dce8ff` | Stars, at 60% |
| `--ring` | `#6c95d2` | `#4a6ea8` | Orbit dots |
| `--on-sky`, `--on-sky-muted` | `#ffffff`, `#cfddf5` | `#f2f6ff`, `#b5c7e6` | Text on the sky |
| `--sky-line` | `#4c7bc2` | `#35558c` | Borders on the sky |
| `--sky-success`, `--sky-danger` | `#a5f5c0`, `#ffb3a6` | `#8cebae`, `#ffb3a6` | Done and failed on the sky |
| `--field` | `#0c3168` | `#0a1f42` | Task field; scrim at 50% |
| `--sun`, `--on-sun` | `#ffc145`, `#1d1504` | same | Primary buttons, working state, beam |
| `--page`, `--panel` | `#eef2f8`, `#fbfcfe` | `#161d2b`, `#212b3d` | Reading area; selected run and dialog |
| `--text`, `--muted` | `#0c1d3a`, `#4a5b78` | `#edf2fa`, `#a9b6cc` | Reading text |
| `--line` | `#c6d1e2` | `#35425a` | Dividers and borders |
| `--success`, `--danger` | `#1a7343`, `#b3301f` | `#6fd28b`, `#ff9a8a` | Outcome text |
| `--planet-researcher` | `#1f7fb5` | `#62c6f0` | Step marks |
| `--planet-writer` | `#c25a20` | `#f28f52` | Step marks |
| `--planet-checker` | `#2c8a54` | `#6fd28b` | Step marks |
| `--planet-logger` | `#7d4db3` | `#bd90e8` | Step marks |
| `--planet-notifier` | `#bf4467` | `#f3839d` | Step marks |

An agent the design does not name gets the writer's shape in a fixed hue taken from its name.

## Type

Two families from one Google Fonts stylesheet, with system fallbacks.

- **Jersey 15**: title 48/44, headings and run state 32/32. A title that does not fit drops to 32/32 and wraps.
- **Atkinson Hyperlegible Next**: planet names 700 19/24, body 16/24, result text 18/30, small text 15/22, controls 600 16/24.

## Shape and spacing

Corners are 4px. Borders and dividers are 2px; the approval dialog has a 4px Sun-coloured border. Controls are at least 44px high. There are no shadows, gradients or blurs.

## Pixel art

`ART` in `web/index.html` holds the pictures exported from Figma as packed colour grids. Do not redraw them by hand; export again from Figma.

- Sky and Sun use 8px cells. Planets, stars and orbit dots use 4px cells.
- On a phone the Sun uses 3.2px cells and planets use 3px cells.
- The sky mirrors itself when the window is larger than the drawing.

## Stage

| State | Planet |
| --- | --- |
| Waiting, not started, not sent | On its orbit, off the line, 55% opacity |
| Working | On its orbit, full opacity, three sparks above it on a desktop |
| Done | In line with the Sun's centre |
| Failed | Off the line, 55% opacity, pixel cross |
| Picked | White corner brackets |

The beam runs from the Sun to the last planet of the unbroken row of finished steps. A failure stops it, even though the logger still runs. Names and step words are real buttons that open step details. The canvas is hidden from assistive technology.

## Layout

- **1200px and up**: runs 344px, main column, activity 348px. The main column sets the height; the side columns scroll.
- **900 to 1199px**: runs 296px; activity moves below the main column. Planets move closer and shrink when crowded.
- **Below 900px**: one column. The Sun sits above a vertical row of planets with labels to the right. Runs open in a drawer that also holds the theme button. Activity is not shown.

## Main column

| Run state | Content |
| --- | --- |
| Start screen | Three example tasks |
| Planning, running | "Found so far": the researcher's facts and their source |
| Waiting for approval | A short note behind the dialog; read-only message in a replay |
| Complete | The reply, Replay run, Copy reply, fact source |
| Partly done | The reply and what the checker found |
| Needs your input | The question and Edit the task |
| Rejected | The kept draft and Run again |
| Failed | What failed, what to do next, the unchecked draft |
| A picked planet | Task, time, tools and output |

## Words

Plain sentences with real numbers. Never claim more than the events prove: a dry run says "nothing was sent", and a stored approval says "You approved sending it" because the event does not record delivery.

## Approval

The dialog is the only modal. It shows the stored message in full. Focus stays on Reject and Approve and send; arrow keys scroll the message; Escape and outside clicks do nothing.

## Motion

Planets ease into line and the beam grows in about a second. Sparks blink while a planet works. Nothing else on the stage moves. With `prefers-reduced-motion` positions change at once and sparks hold still. Drawing stops when nothing moves, when the tab is hidden, and when the stage is off screen.
