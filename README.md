# MEXORA Growth OS · Official Website

Public brand and interactive product showcase for **MEXORA**, an AI-native customer growth and revenue operating system built for high-trust financial businesses—FX/CFD brokerages, insurance, banking and wealth management.

🌐 **Live site:** https://michael0106.github.io/mexora-growth-os/ (English: https://michael0106.github.io/mexora-growth-os/?lang=en)

## Product runtime

This repository hosts the marketing and interactive product showcase site. The working product runtime lives in its own repository:

👉 **[michael0106/mexora-core](https://github.com/michael0106/mexora-core)** — NestJS + PostgreSQL + zero-build SPA.

Run `mexora-core` locally to create an account and experience the full product: Customer 360 & relationship graphs, strategy cards, growth plans, automated journeys, unified outreach center, multi-platform social matrix, AI Content Copilot, sales WinPlans, deal forecasting and L0–L4 governance.

## What the site covers (fusion edition)

- **Monumental, non-interactive hero** — centered eyebrow, headline and value proposition in the established navy-and-champagne visual system, followed by a pure-visual growth command core (orbital rings, six capability nodes and four symmetric glass insight cards). No clickable demo controls inside the hero stage; only gentle pointer parallax and ambient light motion.
- **Industry paradigm benchmark** — the full “记录过去，不等于赢得未来” comparison table across Traditional CRM, Marketing Automation & Journeys, and the MEXORA Growth Execution Hub, paired with four headline metrics.
- **Six symmetric capability modules (2×3 equal-grid)** — relationship graph node spotlight, strategy/plan/journey flow simulation, unified outreach channel tabs & queue status, multi-platform social distribution waves, deal forecast crosshair with WinPlan cycle, and L0–L4 autonomy dial with live compliance audit stream.
- **Full-funnel business playbook** — four scenario tabs combining concise value narratives with curated interactive stages: AI Content Studio (platform-tailored copy, poster and H5 previews from one brief), nurture & outreach orchestration, WinPlan bottleneck diagnosis & win strategy cycle, and attribution & four-eyes governance funnel.
- **Vertical playbooks, vision, ROI & architecture** — FX/CFD, Insurance and Wealth playbooks, positioning vision, ROI calculator, technical architecture and FAQ, plus a native `<dialog>` pilot planner that generates a 30/60/90-day rollout blueprint locally in the browser (copy or download `.md`; no form data leaves the browser).

## Visual & UX principles

- **Symmetry and visual discipline first:** two-column capability cards share identical dimensions, typography, demo window chrome and visual weight.
- **Controlled interaction density:** modules favor ambient live motion and hover feedback over dense click targets; each interactive surface exposes only one small control group.
- **High-fidelity module demonstrations:** inline HTML/CSS/SVG product visuals matching the product's own component language—no raw backend screenshots and no abstract AI-generated 3D concept art.
- **Bilingual and accessible:** Chinese / English via `?lang=zh|en` and saved preference, keyboard-accessible tabs and native `<dialog>`, visible focus states and `prefers-reduced-motion` support.

## Repository structure

```text
.
├── index.html                # Single-file site: inline CSS, bilingual dictionaries and native JS interactions
├── assets/
│   └── og-cover.png          # Social share card rendered from the brand hero
└── README.md
```

## Local preview

Serve the folder over HTTP (or open `index.html` directly):

```bash
python3 -m http.server 8765
# Open http://127.0.0.1:8765/
```
