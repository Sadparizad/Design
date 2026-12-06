# Design

This folder holds the design work for the product: feature specs, the rules the AI agent follows, the design system links and the skills.

## Important files

| File | What it is |
|---|---|
| [`AGENT.md`](AGENT.md) | The guide the AI agent starts from, with its rules and jobs |
| [`product/product-prd.md`](product/product-prd.md) | Product facts: languages, platforms, owners |
| [`product/persona.md`](product/persona.md) | The users |
| [`product/user-journey-map.md`](product/user-journey-map.md) | The user journey map |
| [`product/design.md`](product/design.md) | Design language and tokens |
| [`product/design-system/figma.md`](product/design-system/figma.md) | Links to the design system Figma files |
| [`features/_template/spec.md`](features/_template/spec.md) | The template for a feature spec |
| [`features/_template/strings.json`](features/_template/strings.json) | The template for a feature's texts |
| [`features/_template/README.md`](features/_template/README.md) | The template for a feature's status and links |
| [`skills/`](skills/) | One folder for each skill the agent follows |

## Staying in sync with GitHub

Git carries these files to and from GitHub.

- Before you start working, pull the latest changes.
- After you change files, push your changes.

## What lives where

| Folder | What is in it |
|---|---|
| `product/` | Product facts, personas, design language, design system links |
| `features/` | One folder per feature: README (status and links), spec, strings |
| `skills/` | Instructions the agent follows for a repeatable job |

## How a feature moves

1. **PRD to spec.** Run the `spec-from-prd` skill. It writes the feature's `spec.md` and `strings.json`.
2. **Complete the design.** Run the `complete-design-in-figma` skill. It designs every other state, flow, step and variant from the spec, using the design system, and does not change `spec.md` or `strings.json`.
3. **Review.** The designer reviews the finished design in Figma.
4. **Handoff.** The designer runs the `links-from-figma` skill on the one Figma link. The agent pulls out the link of every frame, with a title, and puts them in the feature's `README.md`. The designer shares the feature with the developers and sets `status` in the same file.
5. **Implement.** The front end is built from the design and pushed to the repo.
6. **Update `design.md`.** When a new version of the front end is pushed, run the `update-design-md` skill. It updates `product/design.md` if the UI changes call for it.

## Skills

| Skill | Use it when |
|---|---|
| `spec-from-prd` | You have a PRD, a link or a few sentences and need a new `spec.md`. It also reads the personas, journey map, module feature list and `design.md` |
| `links-from-figma` | You have a handoff link in Figma and want every frame listed, with a title, in the feature's `README.md` |
| `complete-design-in-figma` | The designer drew the key screens of a journey in Figma, and every other screen and state must be designed from the spec |
| `update-design-md` | A new version of the front end is pushed, and `product/design.md` may need to follow the UI |
| `design-qa` | A prototype is ready and must be checked against Figma, `design.md` and the spec |

## Working with the AI agent

The agent starts from `AGENT.md`. Before it designs or writes anything, it reads:

- `product/`: the PRD, personas, journey map, `design.md` and the design system links.
- The feature's `spec.md` and `strings.json`.

When the agent has a skill for the job, it follows the skill's steps. Tell it the skill name, for example "run complete-design-in-figma on <feature-name>".
