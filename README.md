# TaskTiva design task — Review screen: compare a delivery with its brief

A single self-contained screen for a marketplace like TaskTiva: the reviewer compares a
delivery with the brief, point by point, then approves, asks for changes or rejects.

## Files

- `index.html` — the screen. Inline CSS, inline SVG and a small inline script; no outside files.
- `review-1280.png`, `review-390.png` — light theme screenshots at 1280 and 390 px wide.
- `review-1280-dark.png`, `review-390-dark.png` — dark theme screenshots.

Open `index.html` in any browser (no server, no network). Add `?theme=dark` to the URL to
start in the dark theme.

## What it shows

- The brief: four acceptance points.
- Delivery vs brief: for each point, the brief line, what the delivery shows (a quote),
  a status chip (Met / Not met) and a checkbox to accept that point.
- A summary: 3 of 4 acceptance points met, 1 needs a fix.
- Notes for the worker (textarea).
- Three actions: Approve delivery, Ask for changes, Reject, with a live status message.

## Accessibility

- Contrast meets WCAG 2.2 AA in light and dark. Measured ratios:

  | Pair | Light | Dark |
  |---|---|---|
  | Body text on page | 17.82:1 | 15.70:1 |
  | Muted text on page | 7.56:1 | 8.79:1 |
  | Accent link on page | 8.04:1 | 8.78:1 |
  | Button text on accent | 8.04:1 | 8.33:1 |
  | Met chip | 6.67:1 | 8.21:1 |
  | Not met chip | 6.67:1 | 8.99:1 |
  | Danger text | 6.94:1 | 7.92:1 |
  | Text on panel | 16.32:1 | 13.97:1 |

- Keyboard: a skip link, a visible 3 px focus outline, native `button`, `input type=checkbox`,
  `textarea` and `details/summary` controls; the theme toggle is a real button with `aria-pressed`.
- The theme follows `prefers-color-scheme` by default and can be switched with the button.
- The logo SVG has `role="img"` and an `aria-label`; other marks are text.
- The decision message uses `role="status"` and `aria-live="polite"`.

## Licence

All drawings are original (the check-mark logo). No third-party assets.
