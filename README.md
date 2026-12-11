# StageClock :: Presentation & Speaker Urgency Timer

A zero-dependency, **single-file HTML** presentation countdown and speaker timer designed to give presenters clear visual pacing and urgency during talks, pitches, and workshops.

Everything lives inside [`index.html`](./index.html) with embedded CSS and vanilla JavaScript. Open it directly in any browser offline, share the file with colleagues, or host it as a static page on GitHub Pages.

### ▶ [Launch Live Timer](https://jpbasto.github.io/stageclock-timer/)

No install, no sign-up: opens straight in your browser.

![StageClock circular presentation timer showing speaking countdown and fixed red overtime wedge](./public/assets/aistudio/image_b99c9c4f.png)

## Why Use StageClock?

- **Built for a quick glance from across the room**: Instead of tiny progress bars or jarring popups, a high-contrast circular dial shows your remaining speaking time shrinking toward a clear red wrap-up zone.
- **Zero installation**: No accounts, servers, or build tools required to run it on a laptop, tablet, or stage confidence monitor.
- **Predictable overtime tracking**: Keeps counting past `00:00` so moderators and speakers always know exactly how far over time a talk has run.

## Features

- **Circular Urgency Dial with Two Display Modes**
  - **Wedge (Default)**: A single 360° circle empties clockwise toward a fixed red wedge marking your final wrap-up window at the end of the talk.
  - **Extra Round**: Splits your talk into two full 360° rotations: Round 1 empties a clean neutral circle across your main speaking time (`total − wrap-up`), and Round 2 turns full red and empties clockwise across your wrap-up window.
- **Past-Zero Overtime Counter**: Keeps counting upward (`+00:01`, `+00:02`, ...) once time reaches `00:00`, paired with a subtle outer pulse (honoring `prefers-reduced-motion`).
- **Quick Presets & Custom Timing**:
  - Speaking duration presets (`2 min`, `5 min`, `10 min`, `15 min`) plus custom minutes and seconds inputs (`5s` up to `180m`).
  - Red Overtime Zone configurable in **Seconds** (preset buttons automatically adapt to ~10%, 15%, 20%, and 25% of your selected speaking duration) or **Percent**, plus custom input.
- **Focus View**: Expands the dial with a wider ring, removes extra metadata, hides configuration controls, and shrinks buttons to compact icon-only controls for clean stage or confidence-monitor viewing.
- **Switchable Dark & Light Themes**: High-contrast dark stage mode and clean light mode, persisted locally alongside your last configuration via `localStorage`.
- **Drift-Free Timing & Tab Title Sync**: Uses a monotonic clock (`performance.now()`) and `requestAnimationFrame` (with background tab syncing) so elapsed time stays accurate even if you switch to your slide deck, while showing the live countdown in the browser tab title.

## Quick Start

### Option 1: Open Directly (No Build Required)

1. Open [`index.html`](./index.html) and click **Download raw file** (or clone this repository).
2. Double-click `index.html` to open it in any modern browser. It works offline via `file://` with no Node.js or internet connection required.

### Option 2: Host Free on GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages** in your repository.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and `/ (root)` folder, and click **Save**.
4. Your live timer will be available at `https://<your-username>.github.io/<your-repo>/`.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Start / Pause / Resume timer |
| `R` | Reset timer |
| `F` | Toggle Focus View |
| `T` | Toggle Dark / Light theme |
| `Esc` | Exit Focus View (or unfocus active input) |

## Customizing

Because the entire app is contained in [`index.html`](./index.html), you can customize theme colors (via the `:root` and `html.dark` CSS variables at the top of the file) or edit default duration presets directly in one place.

## Optional Local Dev Server

Not needed to use the timer. If you want a local server with live reload, the only dependency is Vite:

```bash
npm install
npm run dev      # Starts local preview on port 3000
npm run build    # Outputs static bundle to dist/
```
