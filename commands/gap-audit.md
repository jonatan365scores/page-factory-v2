---
name: gap-audit
description: Run a semantic competitor content gap audit on a local HTML file
---

# /gap-audit

## Usage

```
/gap-audit "/path/to/article.html"
/gap-audit "https://example.com/article"
```

## What You Do

You are the orchestrator for a competitor content gap audit. Follow these steps exactly.

### Step 1: Parse the source input

Extract the source input from the user's command. It can be either a local file path or a live URL.

If no input was provided, ask:

> Please provide the source article to audit — either a local file path or a live URL. Examples:
> `/gap-audit "C:\Users\jonathan\Documents\article.html"`
> `/gap-audit "https://example.com/article"`

### Step 2: Validate the input

- **If it starts with `http://` or `https://`** → it is a live URL. Accept it as-is.
- **If it is a file path** → confirm it ends in `.html` or `.htm`. If not, tell the user and stop.

### Step 3: Create a run workspace

Generate a run ID using the current ISO timestamp (format: `YYYY-MM-DDTHH-MM-SS`).

Create the workspace directory path: `data/workspace/{run-id}/`

Tell the user:
> Run ID: `{run-id}`
> Output will be saved to: `data/workspace/{run-id}/competitor-gap.html`

### Step 4: Invoke the gap auditor agent

Pass control to the `content-competitor-gap` agent with:

- The HTML file path (from Step 1)
- The workspace directory: `data/workspace/{run-id}/`

The agent will handle asking the user for competitor URLs, crawling, analysis, and writing the output report.

### Step 5: Confirm completion

When the agent finishes, tell the user:

> Audit complete. Open the report at:
> `data/workspace/{run-id}/competitor-gap.html`
