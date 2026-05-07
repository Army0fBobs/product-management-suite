# product-management-suite

A suite of Claude Code plugins for product managers. Coaching, planning, research, and more — each plugin a sharp tool aimed at a real PM workflow.

## Install (recommended — via marketplace)

```
/plugin marketplace add Army0fBobs/product-management-suite
/plugin install initiative-creator@product-management-suite
```

That's it — Claude Code handles cloning, caching, and updates.

## Install (alternative — local clone, for development)

If you want to hack on the plugins yourself:

```bash
git clone https://github.com/Army0fBobs/product-management-suite.git ~/product-management-suite
/plugin add ~/product-management-suite/initiative-creator
```

## Plugins

### [Initiative Creator](initiative-creator/)

A conversational PM coach that walks you through creating an expertly-articulated product initiative — Insight → Initiative → KPIs (hierarchical, with retention and revenue-vs-margin) → Epics → Pitch.

Output is a single markdown file you can paste into Notion, Linear, or Jira. Your PM profile (reporting stack, default KPIs, etc.) lives at `~/.initiative-creator/` and never enters this repo. Initiative documents are written to whatever working directory you run it from.

```
/plugin install initiative-creator@product-management-suite
/initiative:init
cd ~/wherever-makes-sense
/initiative "your initiative title"
```

See [initiative-creator/README.md](initiative-creator/README.md) for full setup and usage.

---

## Feedback

Plugins in this suite ship with an `/improve` slash command. Type `/improve` from inside Claude Code, answer two short questions, preview the issue, and it gets filed against this repo via your `gh` CLI (or a browser fallback if you don't have `gh`). Bob reviews and ships fixes from there. Issues land at [github.com/Army0fBobs/product-management-suite/issues](https://github.com/Army0fBobs/product-management-suite/issues).

---

More plugins coming.
