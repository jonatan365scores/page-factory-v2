# Page Factory V2 — Market Research & Competitor Gap Auditor

Claude Code workspace with two ready-to-run slash commands for the iGaming market.

## For teammates — how to run it

1. **Clone this repo** and open the folder in Claude Code (VS Code extension, desktop app, or `cd` into it with the CLI).
2. The commands, agents, and skills under [.claude/](.claude/) load automatically — no install step.
3. Run a command in chat:

   ```
   /market-research "Mexico"
   /market-research "Brazil" "Best Bookmakers"
   /gap-audit "/path/to/your/article.html"
   ```

That's it. No plugin install, no marketplace.

## What's here

| Path | Purpose |
|------|---------|
| [.claude/commands/market-research.md](.claude/commands/market-research.md) | `/market-research` entry point |
| [.claude/agents/market-research.md](.claude/agents/market-research.md) | The market research agent (Opus) |
| [.claude/commands/gap-audit.md](.claude/commands/gap-audit.md) | `/gap-audit` entry point |
| [.claude/agents/content-competitor-gap.md](.claude/agents/content-competitor-gap.md) | Competitor gap auditor agent |
| [.claude/skills/](.claude/skills/) | Market knowledge, SEO, brand voice, audit patterns |
| `data/WC intent generic -lean version.txt` | Page-type intent definitions (referenced by `--page-type`) |
| `data/workspace/{run-id}/` | Per-run output (JSON + HTML), git-ignored |

## Known limitations (read before running)

- **Reddit is unreachable** from Claude Code's fetch layer (HTTP 403 network-security wall on every server-side request). Forum/community sentiment from Reddit cannot be scraped automatically. Workarounds: paste thread text directly, or supply non-Reddit mirrors / Wayback snapshots.
- **Major odds aggregators** (SportyTrader, OddsChecker, LegalBet, Oddspedia) are bot-walled (403). Expect a partial crawl; the report logs every failure and continues.

## Notes

- `.claude/settings.local.json` holds personal permission settings — each teammate gets their own; don't rely on it being shared.
- The placeholder-text guard in [hooks/hooks.json](hooks/hooks.json) is a bash plugin hook and is **not** auto-loaded in project mode. It's optional; to enable it, port it into `.claude/settings.json` under `hooks`.
