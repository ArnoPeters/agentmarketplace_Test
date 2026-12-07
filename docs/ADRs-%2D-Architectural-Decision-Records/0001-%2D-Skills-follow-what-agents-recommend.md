# Subject: Skills follow what agents recommend when asked to create a skill

[[_TOC_]]

- Status: accepted
- Date: 2026-12-04
- Deciders: Arno Peters
- Related ADR's
  - None - first decision recorded for this repository.

---

## Problem Statement

This repository holds skills for different agents. What should a skill look like and where should it live, when there is no authoritative standard to follow?

---

## Decision

Chosen option: "Follow what the agents themselves recommend", because the skill format is largely fixed, and the vendors built their skill-creation tooling to write good skills. Trying to do better than that tooling can backfire. A skill is a folder with a `SKILL.md` that has `name` and `description` frontmatter, kept under `.agents/skills/<name>/`.

We currently base skills on that recommendation only. We do not define our own conventions on top of it, and we do not check it against vendor documentation.

---

## Motivation

### Why this decision matters

1. Every skill written here follows the same shape, so it works the same for each tool that installs the plugin.
2. The vendors know how their tools read skills. A skill that departs from what their tooling writes risks not being read the way it was meant.
3. We do not know how the skill formats will evolve. Not owning a convention means there is nothing of ours to migrate when they change.

### Options considered

#### Option 1 - Follow what the agents recommend

1. **Pro**: No conventions of our own to write down or maintain.
2. **Pro**: The vendor tooling is built to write good skills for its own tool.
3. **Pro**: Matches what most agents produce when asked, so new skills need little rework.
4. **Con**: The recommendation is not an authoritative source. It can differ between agents and change over time.

#### Option 2 - Define our own skill conventions

1. **Pro**: Full control, and a documented standard for every skill.
2. **Con**: Has to be written and kept in step with each tool, and may drift from what the tools expect.
3. **Con**: Doing better than the vendor tooling is hard, and the attempt can backfire.
4. **Con**: Premature while the formats are still moving.

---

## Links

### Related work items

1. None.

### Further reading

1. [Agent skills discovery](../Context/Agent-skills-discovery.md) - how each tool finds skills in `.agents/skills`, and the sources behind this.
