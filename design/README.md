# Design

This folder holds the design work for the product: feature specs, the rules the AI agent follows, the design system links and the skills.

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

1. **PRD to spec.** Run the `write-feature-spec` skill. It writes the feature's `spec.md` and `strings.json`.
2. **Key screens.** The designer draws the key screens of the journey in Figma and adds the Figma links to the "Links" section of the feature's `README.md`. Run the `links-from-figma` skill on the handoff link if you want every frame listed with a title.
3. **Complete the design.** Run the `complete-design-in-figma` skill. It designs every other state, flow, step and variant from the spec, using the design system, and does not change `spec.md` or `strings.json`.
4. **Handoff.** The designer reviews the finished design, shares it with the developers, and sets `status` in the feature's `README.md`.
5. **Implement.** The front end is built from the design and pushed to the repo.
6. **Update `design.md`.** When a new version of the front end is pushed, run the `update-design-md` skill. It updates `product/design.md` if the UI changes call for it.

Optional, before handoff: run the `design-qa` skill to check a prototype against Figma, `product/design.md` and the spec.

## Starting a new feature

1. Copy `features/_template` to `features/<feature-name>`. Use lowercase words joined with hyphens.
2. Fill in the fields at the top of the new `README.md`: `status`, `owner`, `preview`, `started` and `shipped`.
3. Leave `shipped` empty until the feature ships. The list shows it as "Open".

## Skills

| Skill | Use it when |
|---|---|
| `write-feature-spec` | You have a PRD, a link or a few sentences and need a new `spec.md`. It also reads the personas, journey map, module feature list and `design.md` |
| `links-from-figma` | You have a handoff link in Figma and want every frame listed, with a title, in the feature's `README.md` |
| `complete-design-in-figma` | The designer drew the key screens of a journey in Figma, and every other screen and state must be designed from the spec |
| `update-design-md` | A new version of the front end is pushed, and `product/design.md` may need to follow the UI |
| `design-qa` | A prototype is ready and must be checked against Figma, `design.md` and the spec |

## Working with the AI agent

The agent starts from `AGENT.md`. Before it designs or writes anything, it reads:

- `product/`: the PRD, personas, journey map, `design.md` and the design system links.
- The feature's `spec.md` and `strings.json`.

When the agent has a skill for the job, it follows the skill's steps. Tell it the skill name, for example "run complete-design-in-figma on <feature-name>".

When you correct the agent's output, it asks whether to record the correction as a rule, and adds it to `AGENT.md` or `product/design.md` if you say yes.
