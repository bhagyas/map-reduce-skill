# map-reduce (agent skill)

A lightweight Map→Reduce workflow skill for coding agents.

## Install (skills.sh / `npx skills`)

```bash
npx skills add bhagyas/map-reduce-skill --skill map-reduce
```

List available skills in the repo:

```bash
npx skills add bhagyas/map-reduce-skill --list
```

## What it does

This skill encourages a consistent workflow for batch tasks:

- define the **final artifact** first (the reducer)
- **map**: collect/normalize per-item records (parallelize when possible)
- **reduce**: dedupe, rank, summarize, and emit a single final deliverable

## Badge

Copy/paste into any README:

```md
[![Install with skills.sh](https://skills.sh/badge.svg)](https://skills.sh)
```

## Files

- `skills/map-reduce/SKILL.md`
