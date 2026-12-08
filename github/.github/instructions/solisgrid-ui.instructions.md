
applyTo: "**/*.{html,css,js}"
---

# SolisGrid UI, Motion & Hero Architecture Rules

## Hero Section Geometry
- Full-bleed dark stormy A-frame solar residence backdrop (`#home`) with subtle mouse-move parallax (`#hero-photo-layer`), left-to-right readability scrim, and animated SVG branching lightning strike.
- Floating frosted-glass pill navbar (`rounded-full bg-white/75 backdrop-blur-xl`) with SolisGrid amber icon badge on the left, clean center links, and a golden-amber `Get Solar ->` pill button on the right.
- Two pulsing hotspot callouts (`45min Rapid Diagnostics` and `Solar Absorption 99.4%`) plus an `Explore System Tour` modal trigger.
- Bottom-right curved slate-teal metrics notch (`rounded-tl-[64px] bg-[#0D161E]/95`) with animated count-up metrics (`20+`, `50K`, `10YR`).

## Motion & Scroll Choreography
- Use `IntersectionObserver` on `.reveal-on-scroll` elements for smooth `24px` upward entrance transitions.
- Use animated SVG stroke-dashoffset (`animate-power-flow`) inside the SolisOS phone simulator.

## Mature Footer Standard
- Keep the unified `#070B10` obsidian footer with a realistic, mature field engineering specialist portrait (`#footer-character-stage`) featuring subtle breathing scale motion, an `Engineer On Duty — Lagos NOC Desk` live status badge, interactive ping sweep on click/hover, and live `kW Active` / `96%` battery telemetry synced with the calculator.