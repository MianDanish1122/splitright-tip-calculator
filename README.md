# SplitRight — Tip Calculator & Bill Splitter

A clean, keyboard-friendly tip calculator and bill splitter built with vanilla HTML/CSS/JS. No framework, no build step, no dependencies — just open and use.

---

## How to Run

### Option 1 — Just open it (no server needed)
```bash
open index.html
# or on Windows
start index.html
# or on Linux
xdg-open index.html
```

That's it. No install, no npm, no build step.

### Option 2 — Serve locally (optional, for a more realistic environment)
```bash
# Python (comes pre-installed on most machines)
python3 -m http.server 8080
# Then open http://localhost:8080 in your browser
```

### Deployed URL
> _(Add your Vercel / Netlify / GitHub Pages URL here after deploying)_

---

## Stack

Vanilla HTML, CSS, and JavaScript — no frameworks, no bundlers.

The only external dependency is two Google Fonts (`Syne` + `DM Mono`), loaded via a single `<link>` tag. The app works offline too — fonts just fall back to system sans-serif and monospace.

---

## Features

- Live calculation — results update on every keystroke, no "Calculate" button
- Preset tip buttons (5 / 10 / 15 / 18 / 20 / 25%) with a custom % input
- Inline field-level validation with graceful error appearance/disappearance
- Rounding policy: shares rounded **up** to nearest paisa — remainder shown transparently
- Reset button returns the app to a clean initial state
- Fully keyboard-navigable (logical tab order, Enter on Bill jumps to People)
- Works on 360px phones and 1440px laptops
- No window.alert, no browser-default tooltips
