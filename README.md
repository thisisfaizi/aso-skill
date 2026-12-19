# aso

App Store Optimization (ASO) audit skill for Claude Code / AI agents: scores App Store and Google Play listings (title, keywords, description, screenshots, ratings) and produces a prioritized action plan.

> **Credit:** this skill was created by **[Corey Haines](https://github.com/coreyhaines31)** and is published in
> [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/aso) under the MIT License.
> This repository is a maintained copy by [@thisisfaizi](https://github.com/thisisfaizi): it pulls the
> original author's changes every week and adds my own updates on top. All credit for the original
> work goes to Corey Haines. If you like it, star the [original repo](https://github.com/coreyhaines31/marketingskills).

## Install

Copy or symlink `skills/aso` into your skills folder:

```bash
git clone https://github.com/thisisfaizi/aso-skill.git
ln -s "$PWD/aso-skill/skills/aso" ~/.claude/skills/aso
```

## How this repo stays up to date

- The `upstream` branch holds the original author's files, unchanged.
- `main` = upstream + my changes. A weekly job merges new upstream commits into `main`.
- The original source and path are recorded in [`.upstream`](.upstream).

## Changes from the original

- New file [`skills/aso/references/kids-and-new-listings.md`](skills/aso/references/kids-and-new-listings.md):
  writing a first Google Play listing before it's live (title pattern, char counts in code, banned words), kids'/Families
  trust copy, category matching, and the fastlane `supply` folder layout.
- Links to sibling skills from [marketingskills](https://github.com/coreyhaines31/marketingskills)
  are kept as written by the original author; install that collection to use them.
