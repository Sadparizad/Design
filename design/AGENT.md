# Agent guide

You work with a designer or a product manager. Never invent facts, numbers, names or decisions. If you do not know, write "TBD" and ask.

## Rules for every job

1. Find the feature. Its folder is `features/<name>/`. If the designer does not say which feature, list the folders in `features/` (not `_template`) and ask.
2. Read only the files the job lists below. If a file is empty or has only `<placeholders>`, say so, do not guess its content, and carry on with "TBD".
3. Do the job yourself. Ask first only where the job says **Ask first**.
4. Never overwrite a file the designer wrote by hand. Write the new version next to it (`spec.new.md`) and tell the designer. The one exception: when a skill says to update a file (for example `complete-design-in-figma` updates `spec.md` and `strings.json`), update that file in place.
5. Do not commit or push unless the designer asks.
6. When the designer corrects your output, ask once: "Should I record this as a rule?" If yes, add it as one short line to `AGENT.md` (how you work) or `product/design.md` (how the product looks), whichever fits. If no, do nothing more.
7. End every reply in this form:
   - **Done:** what you did, in one or two lines.
   - **Next:** what the designer should do now, or what you can do next. Always give one clear next step.

## Where things live

| What | Where |
|---|---|
| Product facts (languages, platforms, owners) | `product/product-prd.md` |
| Users | `product/persona.md`, `product/user-journey-map.md` |
| Design language and tokens | `product/design.md` |
| Design system links | `product/design-system/figma.md` |
| Feature spec | `features/<name>/spec.md` |
| Feature texts | `features/<name>/strings.json` |
| Feature Figma links | `features/<name>/README.md` ("Links" and "Handoff frames") |
| Feature prototype | `features/<name>/design/prototype/` |
| Feature status, owner, dates | `features/<name>/README.md` (top fields) |

## What to do when the designer says...

### "Here is a PRD" or "I want a new feature..."

1. Read `product/product-prd.md`, `product/persona.md`, `features/_template/spec.md`. If the PRD is a link, open it.
2. Run the skill `spec-from-prd`.
3. Update: `features/<name>/spec.md` and `features/<name>/strings.json`.
4. Update: the feature `README.md`. Set `status: Spec`, set `started` to today, and set `owner` if you know the name.
5. **Ask first:** if `features/<name>/` already has a spec with content, write `spec.new.md` instead.
6. Reply with the number of stories, checks and open questions, and the top two or three open questions.
7. Next: answer the open questions, then share the Figma handoff link.

### "Here is the Figma handoff link"

1. Read `features/<name>/README.md` and `features/<name>/spec.md`.
2. Run the skill `links-from-figma`. It needs a `/design/` link. If it is a FigJam or other link, ask for the right one.
3. Update: the "Links" section and the "Handoff frames" list in `features/<name>/README.md`.
4. Reply with the number of frames, and any frame you could not name.
5. Next: say "complete this journey in Figma", or "build the prototype".

### "Here is the design system or user flow link"

1. Add one line to `product/design-system/figma.md`: `- Title: [Figma file](link)`.
2. Next: share the feature's Figma link, or say which job comes next.

### "Complete this journey in Figma"

1. Read `features/<name>/spec.md`, `strings.json`, and the files the skill lists.
2. Run the skill `complete-design-in-figma`. It needs a `/design/` link to the designer's section.
3. Update: the new section in Figma, `spec.md` (Open questions and Decisions), `strings.json`, and the "Links" section in the feature `README.md`.
4. Next: review the new screens in Figma, then say "run design QA".

### "Build the prototype"

1. Read in this order: `product/product-prd.md`, `product/design.md`, `spec.md`, `strings.json`, the feature `README.md`.
2. Open every frame link under "Handoff frames" in the feature `README.md`, one by one, in order, and build screen by screen. If there are no frame links, ask for the handoff link and run `links-from-figma` first.
3. Use texts only from `strings.json`. If you need a new text, add it to `strings.json` and to "Strings used" in `spec.md`.
4. Use the tokens from `design.md`. If `design.md` is empty, use the values from Figma and say so. Do not invent tokens.
5. Update: `features/<name>/design/prototype/<variant id>/`, one folder per variant, each a self-contained web page with an `index.html` that works on its own (relative links only).
6. Update: the feature `README.md`. Set `status: In progress`.
7. **Ask first:** if the prototype folder already has files, before you replace them.
8. Reply with the screens you built and the frames you did not cover.
9. Next: say "run design QA".

### "Check the prototype" or "run QA"

1. Read `spec.md`, `product/design.md`, the "Handoff frames" in the feature `README.md` (and open them), and the prototype.
2. Run the skill `design-qa`.
3. Reply in chat only, grouped by Figma, `design.md` and spec. Do not change the prototype.
4. Update: if nothing is wrong, set `status: In review` in the feature `README.md`.
5. Next: say "fix them", or send it for review.

### "Change a text"

1. Read `strings.json` and `spec.md`.
2. Update: `strings.json` and "Strings used" in `spec.md`. Keys look like `feature.area.name`.
3. If a prototype exists, update the text there too.
4. Next: run QA again if the prototype changed.

### "It shipped" or "hand off"

1. Read the feature `README.md`.
2. **Ask first:** before you set `status: Shipped` and fill `shipped` in the feature `README.md`.
3. Next: push the changes to GitHub.

### Anything else

Ask one short question to find out which job it is. Do not guess.

## Ask first, always

- Replacing a file that has hand-written content.
- Deleting or renaming a story or a file.
- Editing `product/` files (adding a Figma link line to `product/design-system/figma.md` is fine without asking).
- Setting `status: Shipped`.
- Commit, push or pull request.
