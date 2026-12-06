# Design

This folder holds the design work for the product: feature specs, the rules the AI agent follows, the design system links and the skills.


## Quick access

| File | What it is |
|---|---|
| [`AGENT.md`](AGENT.md) | The guide the AI agent starts from, with its rules and jobs |
| [`product-prd.md`](product/product-prd.md) | Product facts: languages, platforms, owners |
| [`persona.md`](product/persona.md) | The users |
| [`user-journey.md`](product/user-journey.md) | The user journey map |
| [`design.md`](product/design.md) | Design language and tokens |
| [`tone-of-voice.md`](product/tone-of-voice.md) | The voice and tone of every text, and the rules strings follow |
| [`figma.md`](product/design-system/figma.md) | Links to the design system Figma files |
| [`spec.md template`](features/_template/spec.md) | The template for a feature spec |
| [`strings.json template`](features/_template/strings.json) | The template for a feature's texts |
| [`skills/`](skills/) | One folder for each skill the agent follows |


## Staying in sync with GitHub

Git carries these files to and from GitHub.

- Before you start working, pull the latest changes.
- After you change files, push your changes.


## What lives where

| Folder | What is in it |
|---|---|
| `product/` | Product facts, personas, design language, tone of voice, design system links |
| `features/` | One folder per feature: README (status and links), spec, strings |
| `skills/` | Instructions the agent follows for a repeatable job |


## How a feature moves

1. **PRD to spec.** Run the `spec-from-prd` skill. It writes the feature's `spec.md` and `strings.json`.
2. **Complete the design.** Run the `complete-figma-from-spec` skill. It designs every other state, flow, step and variant from the spec, using the design system, and does not change `spec.md` or `strings.json`.
3. **Review.** The designer reviews the finished design in Figma.
4. **Handoff.** The designer runs the `handoff-figma-to-repo` skill on the one Figma link. The agent pulls out the link of every frame, with a title, and puts them in the feature's `README.md`. The designer shares the feature with the developers and sets `status` in the same file.
5. **Implement.** The front end is built from the design and pushed to the repo.
6. **Update `design.md`.** When a new version of the front end is pushed, run the `update-design-md` skill. It updates `product/design.md` if the UI changes call for it.


## Skills

| Skill | Use it when |
|---|---|
| `spec-from-prd` | You have a PRD, a link or a few sentences and need a new `spec.md`. It also reads the personas, journey map, module feature list and `design.md` |
| `complete-figma-from-spec` | The rest of a journey must be designed in Figma from the spec, starting from the designer's own screens |
| `handoff-figma-to-repo` | You have a handoff link in Figma and want every frame listed, with a title, in the feature's `README.md` |
| `update-design-md` | A new version of the front end is pushed, and `product/design.md` may need to follow the UI |


## Working with the AI agent

The agent starts from `AGENT.md`. Before it designs or writes anything, it reads:

- `product/`: the PRD, personas, journey map, `design.md`, `tone-of-voice.md` and the design system links.
- The feature's `spec.md` and `strings.json`.

When the agent has a skill for the job, it follows the skill's steps. Tell it the skill name, for example "run complete-figma-from-spec on <feature-name>".
