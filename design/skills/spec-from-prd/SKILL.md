---
name: spec-from-prd
description: Write a new feature spec.md from a PRD and the product files (personas, journey map, module feature list, design language, tone of voice). Use when the designer shares a PRD or says "write the spec".
---

# spec-from-prd

Write the spec for one feature, from a PRD or from a few sentences, together with what the product files say about the users, the journey and the design language. The PRD often does not say everything, so the product files fill the gaps and make the spec complete. The spec is the first thing every person and every agent reads, so it must be clear and honest. Never invent facts.

## Inputs

- A PRD: pasted text, a file, or a link. Or the designer's own few sentences.
- A feature name. If there is none, propose a short folder name (lowercase, words joined with hyphens) and ask the designer to confirm.
- The module feature list, if the designer gives it as a file or a link. It is not a fixed file in this repo yet.

## Step 1: Read first

Read these files before you write anything. Read each one once. If a file is empty or only has placeholders, say so, do not guess its content, and use "TBD".

| File | Why you read it |
|---|---|
| `design/features/_template/spec.md` | The template. It is the only structure to follow, exactly, when you create a new spec file. |
| `design/product/product-prd.md` | Language, direction (LTR or RTL), platforms, formats (digits, calendar, currency), owners. |
| `design/product/persona.md` | Who we design for: their goals, pain points, device and context. Every user story must serve a real persona. |
| `design/product/user-journey.md` | Where this feature sits in the user's journey: what comes before and after, entry and exit points, and the moments that go wrong. |
| The module feature list | What the other features of this module do, so the spec shows what this feature depends on and what it must not repeat. Take it from the designer; ask once if it is missing. |
| `design/product/design.md` | The design language and patterns, so the States and Strings use the product's own patterns for empty, error, loading and long text. Read it for patterns, not for colours. |
| `design/product/tone-of-voice.md` | The voice, tone and rules for every text. All strings are written from this file. |
| `design/features/*/spec.md` (other features, not `_template`) | So the stories, states and string keys do not repeat or clash with other features. |

Skip `design/product/design-system/` for now: the spec does not design screens.

## Step 2: Create the feature folder

- Copy `design/features/_template/` to `design/features/<name>/`.
- If `design/features/<name>/` already exists, do not copy the template over it. Update the files in it.

## Step 3: Fill `spec.md`

Keep every heading from the template, in the same order, even if a section ends up empty. Do not rename headings. Do not add IDs anywhere except user stories.

| Section | How to fill it |
|---|---|
| Title | The feature name. |
| Summary | One or two sentences: what it is and who it is for. |
| Problem | Two or three sentences. Who has the problem, and what goes wrong for them. Short. |
| Evidence | Only facts that are in the PRD, the product files or the designer's material: numbers, quotes, links. Write which file each one comes from. If there is nothing, leave the section empty. |
| Out of scope | What the PRD says we will not do, and what the module feature list gives to another feature. If both are silent, leave it empty and add an open question. |
| User stories | Cover each persona the PRD or the journey map says will use the feature, and each step of the journey that this feature owns. One row for each user need, in the form: As a <user>, I want <action>, so that <benefit>. IDs are `US-01`, `US-02`, and so on, in order. One need per story. Do not mix two needs in one row. |
| Acceptance checks | At least one check for each story. Use: Given <situation>, when <action>, then <result>. The "For" column holds the story ID. |
| States | Keep the template rows. Write "Yes" in "Needed" for each state the stories need. Always think about Empty, Error and Long text. Mark "RTL layout" as needed if `product-prd.md` says the product supports RTL. Add rows for states that are special to this feature. |
| Strings used | Draft the words for the main screens. One row for each: a key (`feature.area.name`), the text, and where it appears. Also write the same keys to the feature's `strings.json` (or to the central strings file, if `design/AGENT.md` names one). Write every text from `design/product/tone-of-voice.md`: its voice, the tone for the situation, the structure of titles, buttons and messages, and its word lists. Before you finish, check each string against it. If the file is empty or has only placeholders, say so, write plain neutral texts, and list that in the open questions. |
| Open questions | Everything the PRD and the product files leave unclear, and every place where two of them disagree. Each row has an owner and a temporary answer, so the work can go on. Use a role (PM, Engineering, Design) when you do not know a name. |
| Decisions | Only decisions the PRD states clearly, with who and when. If there are none, leave the table with its placeholder row removed. Never invent a decision. |

Rules for the text:

- Headings stay in English.
- Use short, complete sentences. No filler.
- Never invent numbers, names, dates or research. When you do not know, write "TBD" and add an open question.
- A new feature gets a full spec: all personas, the whole journey step it owns, all states and edge cases. Only a small change (a text fix, one new state) gets a short spec: one story, its checks, and only the states that change.
- When the PRD and a product file disagree, do not choose. Write the question in Open questions and name both files.
- Remove the instruction comments (`<!-- ... -->`) from the template.

## Step 4: Check before you finish

- [ ] All template headings are there, in order, with the same names.
- [ ] User story IDs go `US-01`, `US-02`, ... with no gaps. No other IDs exist in the file.
- [ ] Every story has at least one acceptance check, and every "For" value matches a real story.
- [ ] Every open question has an owner and a temporary answer.
- [ ] No template placeholder like `<Question>` is left, except in sections you left empty on purpose.
- [ ] Every key in "Strings used" is also in `strings.json`.
- [ ] Every string follows `tone-of-voice.md` (or the reply says the file is empty).
- [ ] If the feature's `README.md` has a stage field, set it to Spec.

## Step 5: Tell the designer

Reply in the designer's language, in a few lines:

- What you created, and where.
- How many stories and checks, and how many open questions.
- The two or three open questions that need the designer or the PM first.