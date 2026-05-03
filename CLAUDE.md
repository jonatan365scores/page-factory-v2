# Page Factory V2 — Competitor Gap Auditor

## Overview

Page Factory V2 is a focused Claude Code plugin that runs **semantic competitor content gap audits**. It compares a local HTML article against live competitor pages, identifies your unique subjects (USPs), and surfaces content gaps ranked by saturation and criticality.

---

## Plugin Structure

```
Page Factory V2/
├── agents/
│   └── content-competitor-gap.md   — The gap auditor agent (Opus)
├── commands/
│   └── gap-audit.md                — Entry-point slash command
├── skills/
│   ├── semantic-audit-patterns/    — Topic clustering, scoring, gap detection rules
│   ├── seo-guidelines/             — SEO standards and scoring framework
│   ├── bz-content-style/           — Brand voice and content quality rules
│   └── brazil-betting-market/      — Brazilian iGaming market knowledge
├── hooks/
│   └── hooks.json                  — Placeholder text guard
└── data/
    └── workspace/                  — Audit output files (auto-created per run)
```

---

## Usage

Run a gap audit from the chat:

```
/gap-audit "/path/to/your/article.html"
```

The agent will:
1. Ask you for 3–5 competitor URLs to compare against
2. Confirm before crawling
3. Scrape and de-noise competitor content
4. Identify your USPs (topics you have that competitors don't)
5. Identify gaps (topics competitors have that you're missing), ranked by saturation
6. Flag critical omissions (high-saturation gaps tied to key market research signals)
7. Write the audit report to `data/workspace/{run-id}/competitor-gap.html`

---

## Output

Each audit produces one file:

```
data/workspace/{ISO-timestamp}/competitor-gap.html
```

The report contains:
- **Executive Summary** — counts of USPs, gaps, and critical omissions
- **Table 1: Unique Subjects** — your differentiators, with importance scoring
- **Table 2: Content Gaps** — what competitors cover that you don't, sorted by saturation
- **Crawl Status** — success/failure log for each competitor URL

---

## Key Rules

1. **No hallucination.** Every topic name must be quoted directly from source or competitor text. Never infer or paraphrase topics.
2. **De-noise first.** Strip navigation, footers, sidebars, ads, and legal boilerplate before analysis.
3. **Betting entities are distinct.** Treat each bonus type (freebet, cashback, welcome bonus, etc.) as a separate topic — never merge them.
4. **Cite competitor sources.** Every gap must list which URLs mention it, with hyperlinks.
5. **Critical omissions require evidence.** A gap is only flagged CRITICAL if it's both high-saturation (3+/N competitors) AND appears in market research priorities.
6. **Graceful failure.** If a competitor URL fails to load, log the error and continue with the remaining URLs.
