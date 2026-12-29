# MEXORA Growth OS · Official Website

Public brand and product narrative for **MEXORA**, an AI-native customer growth and revenue operating system built for financial institutions—FX/CFD brokerages, insurance, banking and wealth management.

🌐 **Live site:** https://michael0106.github.io/mexora-growth-os/ (English: https://michael0106.github.io/mexora-growth-os/?lang=en)

## Product runtime

This repository hosts the marketing and brand website. The working product runtime lives in its own repository:

👉 **[michael0106/mexora-core](https://github.com/michael0106/mexora-core)** — NestJS + PostgreSQL + zero-build SPA.

Deploy or run `mexora-core` locally to create an account and experience the full front-end: Customer 360, relationship graphs, strategy and growth plans, automated journeys, unified outreach, the 12-platform social matrix, Content Copilot, sales WinPlans, deal forecasting and governance controls.

## What the site covers

- **Positioning & industry benchmarks** — how a governed growth operating system complements traditional CRM (Salesforce, HubSpot), marketing automation (Braze, Journey Builder) and decision engines (Pega).
- **Six core capability engines** — customer state & graph, strategy & journey orchestration, unified outreach & social matrix, acquisition & attribution, sales win intelligence, and financial governance.
- **End-to-end playbook** — interactive scenario walkthroughs from content acquisition to revenue attribution and win/loss learning.
- **Vertical solutions** — tailored lifecycles and north-star metrics for FX/CFD, Insurance, and Banking & Wealth.
- **Vision & open architecture** — convergence of CRM, CDP, Decision Hub and Engagement layers, plus a seven-layer technical explorer.
- **Value estimator & trial planner** — an interactive ROI estimator and a native `<dialog>` pilot planner that builds a personalized 30-day pilot brief locally in the visitor's browser (copy, download as `.md`, or jump to the runtime repository). No form data is uploaded to any third-party server.

## Visual & UX principles

- All product imagery is bespoke **brand concept art and scenario illustration**, sharing a consistent obsidian-navy, cobalt and champagne-gold visual language. No raw system screenshots are used.
- Copy is restrained and value-led: positioning, workflows and outcomes rather than release-tag or implementation-detail lists.
- Full **Chinese / English** switching (`?lang=zh|en` URL parameter and saved preference), accessible keyboard-navigable tabs, native dialog semantics, and `prefers-reduced-motion` support.

## Repository structure

```text
.
├── index.html                # Single-file site: styles, bilingual dictionaries and interactions
├── assets/
│   └── concepts/             # Optimized concept illustrations and social cover image
└── README.md
```

## Local preview

Serve the folder over HTTP (or open `index.html` directly):

```bash
python3 -m http.server 8765
# Open http://127.0.0.1:8765/
```
