# map-reduce (agent skill)

A lightweight Map→Reduce workflow skill for coding agents.

## Install (skills.sh / skills CLI)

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

## Files

- `skills/map-reduce/SKILL.md`
