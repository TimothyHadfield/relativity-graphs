# progress.md: Relativity & Rocket Physics graphs

## START HERE
Last updated 2026-10-16. Read `CLAUDE.md` (file map, physics, traps), then this file.

## Goal right now
Nothing is in progress. The app is finished and live at https://timothyhadfield.github.io/relativity-graphs/.

## Status
| Area | State |
|---|---|
| Site icon (tab + iPhone home screen) | Added 2026-10-17: blue curve shooting up to a dashed amber "c" line on graph axes; `icon.svg` + `apple-touch-icon.png` |
| Four graphs | Live and working |
| Physics | Checked against textbook formulas 2026-10-16 |
| Tests | None (single HTML file). Verify with phone-view `--eval` |
| Sweep 2026-10-16 | Fixed the observable-universe label threshold and the KE "NaN×" at 0c. Added meta description and CLAUDE.md |

## Authorized next steps
None.

## Standing instructions
- None recorded from Tim for this project yet. The global ones apply.

## Traps
- Touch code lives in `attachChartInteractions`. Touchend is cancelled there so Chart.js never sees a pretend click; the rocket fuel zoom is called by hand after the double-tap window (320 ms).
- README's phone screenshot still shows the old zoomed-out look.

## Decisions
- 2026-12-01: Phone version (Tim's general go for the wave). Viewport tag; smaller graphs and text under 700 px; drag or tap a graph = exact values, double-tap = zoom, tap a rocket line = fuel zoom, a Reset zoom button while zoomed. Laptop pixels unchanged (pixel diff at 1440).
- 2026-12-01: Fixed: zoomed axes showed rounded-off wrong speeds (0.988c read "0.99c" at an odd tick); a fuel zoom after a double-click zoom could put x.min past x.max; Reset zoom left x.min zoomed.
- 2026-10-16: Rocket tooltip threshold for "more than the mass of the observable universe" is now 1.5e53 kg (it was 1e30 kg, about half a Sun). The "~N suns" branch is live again.
- 2026-10-16: KE ratio shows 1.00× at v = 0 (the limit) instead of NaN×. KE uses the cancellation-free form of γ−1.

## NOT verified
- On a real iPhone. Checked only in WebKit with phone-view.

## Rejected / parked
- (none)
