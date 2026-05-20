# ANSWERS.md

---

## 1. How to Run

No installation required. Open `index.html` directly in any modern browser:

```bash
open index.html
```

Or serve locally with Python's built-in server:

```bash
python3 -m http.server 8080
# Visit http://localhost:8080
```

The only external resource is Google Fonts (loaded via CDN). If you're offline, the app still works fully — fonts fall back to system sans-serif and monospace.

---

## 2. Stack & Design Choices

**Stack:** Vanilla HTML, CSS, and JavaScript — no framework, no build tooling, no dependencies. For a single-screen calculator with no persistence, a framework would be pure overhead. Vanilla JS keeps the codebase readable in one file and loads instantly.

**Visual decision 1 — Dark background with a single neon accent (`#b8ff6e`)**

The "per person" result card uses a bright lime-green accent color while everything else stays dark and muted. This creates a clear visual hierarchy: your eye lands immediately on the number that actually matters for the interaction — what each person owes — without reading labels. The three result cards are the same width but the hero card's accent color makes it 10× more salient. This was a deliberate choice over using size to signal importance, because the layout is already constrained to one row.

**Visual decision 2 — Two-column card layout for Bill Amount and No. of People**

These two inputs are placed side by side in a 50/50 grid rather than stacked vertically. The reason: they're semantically parallel (both are "inputs about the situation"), and placing them in the same horizontal zone trains the user's eye to fill them together before moving down to tip selection. On mobile (≤ 480px) the grid collapses to a single column automatically, since thumbs can't comfortably tap a 50% wide field on small screens. The Tip section stays full-width at all sizes because it contains more UI (6 preset buttons + custom input), and it naturally follows after the two primary inputs.

---

## 3. Responsive & Accessibility

**Responsive behavior:**

On a 360px phone, the two-column bill/people row collapses to a single column (`grid-template-columns: 1fr`), preset buttons stay in their 3×2 grid (each button is small enough at ~110px), and the results section collapses to a 2-column grid with the "Each Person Pays" hero card spanning both columns at full width — making it the most prominent element even on the smallest screen.

On a 1440px laptop, the app stays capped at `max-width: 680px` and centers itself. This keeps line lengths comfortable and the interaction density high — the user doesn't have to move their mouse across a 1400px canvas to go from "bill input" to "per-person result."

**Accessibility — handled:**

Keyboard navigation follows a logical tab order: Bill → People → Tip presets (arrow-navigable via tab) → Custom % input → Reset. The tip preset buttons use `aria-pressed` to communicate their active state to screen readers, not just visual color. Error messages are in `role="alert"` containers with `aria-live="polite"` so screen reader users hear validation feedback without losing focus. All inputs have explicit `aria-label` attributes because the visible labels are rendered as decorative `<div>` elements (not `<label>` tags with `for`).

**Accessibility — knowingly skipped:**

Color contrast on the muted text (`#7a7a90` on `#16161a`) falls below WCAG AA for body text (ratio ≈ 3.8:1 vs. the 4.5:1 requirement). I accepted this trade-off because the muted color is used only for secondary labels and units — never for primary values or error messages, which all pass AA. With another day I would either nudge the muted color lighter or convert those labels to `font-size: 14px` where the AA threshold drops to 3:1.

---

## 4. AI Usage

I used Claude (Anthropic) during development in the following specific places:

**Place 1 — Initial CSS architecture for the dark theme**

I asked Claude to draft a CSS variable scheme for a dark UI with a lime accent. It gave me a full `:root` block with ~20 variables. I removed about half of them — it had separate variables for `--accent-hover`, `--accent-active`, `--accent-subtle-2`, etc. I collapsed these into `--accent` and `--accent-glow` (a fixed `rgba` value), because the original scheme was over-engineered for a single-screen app. More variables means more surface area for inconsistency.

**Place 2 — Rounding logic**

I asked Claude to write the per-person share calculation including a `Math.ceil` rounding strategy. It gave me the calculation but showed the remainder as a console log. I changed this to surface the remainder in the UI as a human-readable notice ("Rounded up to avoid underpaying — collecting Rs X total. Rs Y extra covers rounding.") because hiding the rounding from the user felt dishonest — they should know why they're collecting slightly more than the exact total.

**Place 3 — Aria attributes on the preset buttons**

I asked Claude to suggest the right ARIA pattern for a group of toggle buttons. It suggested `role="radio"` inside a `role="radiogroup"`. I switched to plain `<button>` with `aria-pressed` instead, because the tip buttons don't behave like radio inputs (you can deselect them all by typing a custom value), and `aria-pressed` more accurately describes the visual toggle state without implying mutual-exclusivity.

---

## 5. Honest Gap

The custom tip input and preset buttons have a subtle UX friction: when you type a custom value and then clear it, the preset that was previously active doesn't re-highlight — you have to click it again. This happens because clearing the custom field doesn't restore the "active" preset state; it only removes the `active` class from all presets.

With another day, I would track `activeTipPct` more carefully — storing it as a persistent `lastPreset` value and restoring the visual highlight on blur + empty, so the app never appears to have "no tip selected." I would also add a small indicator (a dot or underline) on the last-used preset during custom input, so the user always knows what they'll revert to if they clear the custom field.
