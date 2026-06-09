---
name: market-research
description: Run a competitive market research audit for a target location and optional page type
---

# /market-research

## Usage

```
/market-research "Brazil"
/market-research "Brazil" "Best Bookmakers"
/market-research "Brazil" "Best Bookmakers" --flag-operators "pixbet: check forced rollover claims"
/market-research "Brazil" "Best Bookmakers" --conflict-policy informational
```

The second argument is a **page type header** — a title that matches one of the headers in `data/WC intent generic -lean version.txt` (e.g. `"Best Bookmakers"`, `"Daily Predictions"`, `"How to Bet"`).

Optional flags:
- **`--flag-operators "name: note, ..."`** — comma-separated list of operators to pre-flag for human review, with a short reason note (e.g. `"pixbet: check forced rollover claims, betano: verify current promo structure"`).
- **`--conflict-policy flag|informational|suppress`** — controls how non-regulatory, non-safety data discrepancies are handled at the HITL gate (default: `flag`).

## What You Do

You are the orchestrator for a market research run. Follow these steps exactly.

### Step 1: Parse inputs

Extract arguments from the user's command:

- **`{location}`** (required) — the target market, e.g. `"Brazil"`
- **`{page_type}`** (optional) — a page type header string, e.g. `"Best Bookmakers"`
- **`{operator_flags}`** (optional) — value of `--flag-operators`, parsed as a list of `name: note` pairs. If omitted, set to `[]`.
- **`{conflict_policy}`** (optional) — value of `--conflict-policy`. Must be one of `flag`, `informational`, or `suppress`. If omitted, default to `flag`.

If `{location}` was not provided, ask:

> Please provide the target market (e.g. `"Brazil"`):

If `{page_type}` was not provided, proceed without it — the agent will run in **broad discovery mode**.

### Step 1b: Resolve page intent from page type

If `{page_type}` was provided:

1. Read the file `data/WC intent generic -lean version.txt`.
2. Find the section whose header matches `{page_type}` (case-insensitive, typo-tolerant fuzzy match — e.g. `"Best bookmakeres"` → `"Best Bookmakers"`).
3. Extract the full description paragraph that immediately follows that header line.
4. Set `{page_intent}` to that extracted description text.
5. If no match is found, tell the user:

   > No page type matching `"{page_type}"` was found in `data/WC intent generic -lean version.txt`.
   > Available page types: Hub Page, Daily Predictions, Best Bets — Updating, How to Bet, Best Bonuses & Promotions, WC Winners & Champion Odds, Odds by Group, Knockout Phase & Odds, Best Bookmakers, FAQ & Glossary.

   Then stop and wait for a corrected input.

If `{page_type}` was not provided, set `{page_intent}` to `"(none)"`.

### Step 2: Create a run workspace

Generate a run ID using the current ISO timestamp (format: `YYYY-MM-DDTHH-MM-SS`).

Create the workspace directory path: `data/workspace/{run-id}/`

Tell the user:

> Run ID: `{run-id}`
> Market: `{location}`
> Page type: `{page_type}` *(or "none — broad discovery mode")*
> Page intent: `{page_intent}` *(full description resolved from doc, or "broad discovery — no page intent specified")*
> Operator flags: `{operator_flags}` *(or "none")*
> Conflict policy: `{conflict_policy}`
> Output will be saved to: `data/workspace/{run-id}/market_intelligence_report.json`

### Step 3: Invoke the market research agent

Pass control to the `market-research` agent with:

- `{location}`
- `{page_intent}` — pass the value if provided, or the string `"(none)"` if omitted
- `{workspace_dir}` — `data/workspace/{run-id}/`
- `{operator_flags}` — pass the parsed list, or `[]` if none provided
- `{conflict_policy}` — pass the value (`flag`, `informational`, or `suppress`)

### Step 4: Confirm completion

When the agent finishes, tell the user:

> Market research complete. Open the report at:
> `data/workspace/{run-id}/market_intelligence_report.json`
