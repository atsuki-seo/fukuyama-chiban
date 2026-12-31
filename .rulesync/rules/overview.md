---
root: true
targets: ["*"]
description: "Fukuyama lot-number map overview"
globs: ["**/*"]
---

# FukuyamaChiban

Static web map of Fukuyama lot boundaries and lot numbers. The lines are not survey results.

`AGENTS.md` and the tool-specific rules are generated from `.rulesync/` by `npx --yes rulesync@55.0.0 generate`. `CLAUDE.md` is not generated; Claude Code and Grok both read `AGENTS.md`. Edit `.rulesync/` and regenerate; do not edit the generated files.

See [README.md](README.md) for layout, data sources, and local checks. Do not treat the map as evidence of boundaries, distances, areas, or rights.
