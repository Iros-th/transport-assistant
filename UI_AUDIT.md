# UI audit: Transport Assistant

Branch `ui/polish` (from `perf/speed-pass`). Not pushed, not deployed.
Frontend is static (no build step). Verified: `node --check` passes on every `frontend/*.js`. Python tests not run (pytest not installed here; no backend change).

## Audit result
Already strong: 48px touch targets, 17px base, AA+ contrast in light and dark tokens, `prefers-reduced-motion` present, `aria-pressed`/`aria-live`/`role` used, safe-area handling. Little to fix.

## Changed
- DTU mark (inline SVG, red square + white "DTU") with "Bygget på DTU" in the panel footer (fits: default destination is DTU Lyngby).
- `touch-action: manipulation` on buttons, inputs, links; `text-wrap: balance` on headings.

## Remains
- DTU mark is a drawn approximation, not the official asset. Swap in official SVG (inline, so no SW precache change).
- MapLibre loaded from unpkg CDN (render-blocking CSS, no SRI hash); vendor it or add integrity.
- Inline `style="margin-top:16px"` in index.html; move to CSS.
- Autocomplete combobox lacks `aria-activedescendant` / `aria-controls`.
- No visual regression or screen-reader pass done.
