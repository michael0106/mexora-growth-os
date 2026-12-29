# MEXORA Growth OS · Official Website

Public brand and interactive product showcase for **MEXORA**, an AI-native customer growth and revenue operating system built for high-trust financial businesses—FX/CFD brokerages, insurance, banking and wealth management.

🌐 **Live site:** https://michael0106.github.io/mexora-growth-os/ (English: https://michael0106.github.io/mexora-growth-os/?lang=en)

## Product runtime

This repository hosts the marketing and interactive product showcase site. The working product runtime lives in its own repository:

👉 **[michael0106/mexora-core](https://github.com/michael0106/mexora-core)** — NestJS + PostgreSQL + zero-build SPA.

Run `mexora-core` locally to create an account and experience the full product: Customer 360 & relationship graphs, strategy cards, growth plans, automated journeys, unified outreach center, multi-platform social matrix, AI Content Copilot, sales WinPlans, deal forecasting and L0–L4 governance.

## What the site covers

- **Interactive hero workspace** — a miniature live product stage with switchable modules (cockpit, social matrix, unified outreach, strategy & journeys, sales deals), pointer tilt, AI pulse and double-click energy effects.
- **AI Interactive Lab**
  - *AI Strategy Brain*: preset or custom growth goals rendered into a 4-step reasoning chain and an executable strategy card that can pre-fill a trial plan.
  - *Content Studio*: one brief adapted into platform-specific copy styles for X, RedNote, Telegram, LinkedIn, TikTok and WeChat, paired with poster, H5 landing and tracked-link previews—pushable directly into the Outreach queue below.
- **Six playable capability modules** — social matrix distribution, unified outreach pipeline (click to advance, double-click to pause, sandbox guard), strategy/plan/journey synergy simulator, Customer 360 decision-maker graph, sales forecast crosshair & WinPlan cycle, and L0–L4 autonomy dial with four-eyes approval flow.
- **Business loop & industry benchmark** — interactive relationship map of growth plans, automated journeys and strategy cards, a five-stage customer lifecycle explorer, and an interactive positioning quadrant.
- **Vertical solutions & value estimator** — FX/CFD, Insurance and Wealth visual playbooks plus a 5-slider ROI calculator and a native `<dialog>` pilot planner generating a 30/60/90-day rollout blueprint locally in the browser (copy or download `.md`; no form data leaves the browser).

## Visual & UX principles

- Product visuals are **hand-crafted inline HTML/CSS/SVG high-fidelity module demonstrations** aligned with the product's own component language—crisp, legible at any zoom, zero AI-art artifacts, and no backend screenshots.
- Deep-space navy paired with cobalt, cyan and violet accents conveys an AI-native operating system rather than a static financial brochure.
- Concise value-led bilingual copy (Chinese / English via `?lang=zh|en` and saved preference).
- Pointer, click and double-click micro-interactions in every section, keyboard-accessible tabs and dialogs, visible focus states and `prefers-reduced-motion` support.

## Repository structure

```text
.
├── index.html                # Single-file site: inline CSS, bilingual dictionaries and native JS interactions
├── assets/
│   └── og-cover.png          # Social share card rendered from the interactive product stage
└── README.md
```

## Local preview

Serve the folder over HTTP (or open `index.html` directly):

```bash
python3 -m http.server 8765
# Open http://127.0.0.1:8765/
```
