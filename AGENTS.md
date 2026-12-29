# AGENTS.md

Public static storefront and offline browser demos for JBAI LLC (`gokuthug1/jbai-kits`).

## Structure
- `index.html` — Static catalog linking to Whop checkout pages and free browser demos.
- `demos/token-cost-calculator.html` — Offline LLM token-cost & routing calculator (zero external requests).
- `demos/missed-call-recovery.html` — Interactive HVAC/plumbing & dental missed-call recovery demo.
- `robots.txt`, `llms.txt`, `agents.txt` — Crawler and AI-agent metadata files.

## Rules
- Keep all HTML files 100% offline-capable (zero external CDNs, tracking scripts, or analytics).
- Keep `textarea { resize: none; }` on any textarea inputs.
- Preserve informational disclaimers (starter templates are not legal advice; ROI calculators show modeled estimates only).
