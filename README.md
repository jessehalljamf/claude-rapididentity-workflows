# RapidIdentity Workflows — Claude Skill

A Claude Code skill for authoring, editing, and troubleshooting **RapidIdentity portal workflow** JSON definitions.

## Installation

1. Download [`rapididentity-workflows.skill`](./rapididentity-workflows.skill)
2. Place it in your Claude Code skills directory (typically `~/.claude/skills/`)
3. The skill activates automatically when you work with workflow JSON files or ask about RapidIdentity workflow configuration

## What It Does

Triggers when you:
- Create or modify a workflow JSON file
- Configure workflow action nodes (DSS, approval, condition, email, notification)
- Wire up `valuePairs` to pass data between workflow steps and Connect action sets
- Reference workflow variables like `%{dss.*}`, `%{form.*}`, `%{requester.*}`, `%{recipient.*}`, `%{approval0.*}`, or `%{request.*}`
- Ask about entitlement creation, workflow flow logic, or email action HTML
- Configure an `advancedDssAction`, set up approval routing, or debug `%{}` variable substitution

## Contents

```
rapididentity-workflows/
└── SKILL.md    # Core skill — workflow JSON structure, action node types, variable substitution
```

## Quick Reference

| Need | Location |
|------|----------|
| Workflow JSON structure and action node types | `SKILL.md` § Structure |
| DSS action configuration and `valuePairs` | `SKILL.md` § DSS Actions |
| `%{variable}` substitution reference | `SKILL.md` § Variable Substitution |
| Approval routing and condition wiring | `SKILL.md` § Approval & Conditions |
| Email action HTML patterns | `SKILL.md` § Email Actions |
