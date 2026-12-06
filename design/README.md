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

1. **PRD to spec.** Run the `spec-from-prd` skill. It writes the feature's `spec.md`.
2. **Figma.** Add the Figma links to the "Links" section of the feature's `README.md`. Run the `links-from-figma` skill on the handoff link to list every frame with a title.
3. **Prototype.** Build the prototype and keep the strings in `strings.json`.
4. **Check.** Run the `design-qa` skill. It compares the prototype with Figma, `product/design.md` and the spec, and reports what does not match.
5. **Handoff.** Set `status` to `Shipped` and fill in `shipped` in the feature's `README.md`.

## Starting a new feature

1. Copy `features/_template` to `features/<feature-name>`. Use lowercase words joined with hyphens.
2. Fill in the fields at the top of the new `README.md`: `status`, `owner`, `preview`, `started` and `shipped`.
3. Leave `shipped` empty until the feature ships. The list shows it as "Open".

## Skills

| Skill | Use it when |
|---|---|
| `spec-from-prd` | You have a PRD, a link or a few sentences and need a new `spec.md` |
| `links-from-figma` | You have a handoff link in Figma and want every frame listed, with a title, in the feature's `README.md` |
| `finish-journey-in-figma` | The designer drew a few key screens of a journey in Figma, and every other screen and state must be designed from the spec |
| `design-qa` | A prototype is ready and must be checked against Figma, `design.md` and the spec |
| `sync-design-system` | You want to compare the tokens in `design.md` with Storybook |
| `update-design-md` | `design.md` must be updated after the design language changed |

## Working with the AI agent

The agent starts from `AGENT.md`. Before it designs or writes anything, it reads:

- `product/`: the PRD, personas, journey map, `design.md` and the design system links.
- The feature's `spec.md` and `strings.json`.

When the agent has a skill for the job, it follows the skill's steps. Tell it the skill name, for example "run design-qa on <feature-name>".
