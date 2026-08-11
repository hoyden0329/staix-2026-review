# STAI-X 2026 — Focused Literature Review Dashboard

A static, single-page HTML dashboard summarising ten papers from the 2026
First Conference on Statistics and Trustworthy AI (**STAI-X 2026**, Harvard
University) plus one JSM 2026 paper (**LAMBDA**, published Open Access in
JASA 2026), each read in full and organised by theme.

- **No server, no build step, no dependencies.** Open `index.html` in a
  browser.
- **Everything local.** Title-page thumbnails, styles, and scripts all live
  in this folder. No CDN, no telemetry, no external calls.
- **One file per intent.** `index.html` is the whole app. `assets/` holds
  the title-page images.

## Structure

```
web_dashboard/
├── index.html                  # the whole dashboard
├── README.md                   # this file
└── assets/
    └── title_pages/            # 220 DPI screenshots of each paper's page 1
        ├── synth_causal.png
        ├── haps_conformal.png
        ├── wahkon.png
        ├── risk_controlled.png
        ├── anytime_audit.png
        ├── stavat.png
        ├── lambda.png
        ├── grading_grader.png
        ├── hipaa_agent.png
        └── agentds.png
```

## Local preview

Two options:

**Option A — open directly.** Double-click `index.html`. Everything works.

**Option B — one-line local server (recommended).**
```bash
cd web_dashboard
python -m http.server 8000
# browse to http://localhost:8000/
```

## Deploying to GitHub Pages

1. Push the contents of this folder to a GitHub repository.
2. In the repo settings, enable **Pages** and point it at the default
   branch, root folder.
3. Wait ~60 seconds for the first build. Every asset path in `index.html`
   is relative, so no configuration is needed.

## What's on the page

- **Hero + thesis banner.** The one-line thesis for the ten-paper review.
- **Six things worth remembering.** Short take-home cards, each linking
  through to the paper(s) that back it up.
- **Five shifts worth knowing about.** Compact horizontal strip of the
  research shifts underneath the papers, likewise linked.
- **Ten papers read in full.** Filterable card grid (theme · venue ·
  search). Each card opens a modal with three panels: *What the paper
  does*, *Numbers reported*, *Why this matters*.
- **The papers as an analysis stack.** Six-layer top-down view showing how
  the papers compose into a coherent architecture for trustworthy AI
  analysis: Governance → Validation → Uncertainty → Evaluation →
  Code-generation → Data access.

## Deep links

Append `#<paper-id>` to the URL and the modal opens on load. IDs:
`synth_causal`, `haps`, `wahkon`, `risk`, `audit`, `stavat`, `lambda`,
`grading`, `hipaa`, `agentds`.

## Updating the content

Paper data lives at the bottom of `index.html` as three JS arrays:
`TAKEHOMES` (six cards), `SHIFTS` (five cards), and `PAPERS` (ten paper
entries). Each is self-describing; edit the fields you need.

To add a paper: add its title-page PNG under `assets/title_pages/` and
append a new entry to `PAPERS` matching the shape of the existing ten.
Optionally add it to `STACK` to place it in the analysis-stack section.

## Licence

Summaries and design: released for open sharing under this repository's
licence. Source-paper content and figures remain the property of their
original authors — the dashboard cites the venue and authors of each paper
but does not redistribute the papers themselves.
