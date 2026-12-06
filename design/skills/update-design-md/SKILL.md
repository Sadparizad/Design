---
name: update-design-md
description: Updates product/design.md after the designer pushes a new version of the front end to the repo, based on the UI changes in the code. Use whenever the designer pushes or is about to push a feature's front end, or says "update design.md".
---

# update-design-md

Keep `design/product/design.md` true to the product that is really built. When a new version of a feature's front end goes into the repo, look at what changed in the UI code, and update `design.md` only where those changes make it out of date.

## When this runs

- The designer says they are pushing, or have just pushed, a new version of a feature's front end to the repo.
- The designer says "update design.md".

Run it before the designer pushes, or right after. Do not run it for a push that changed no UI code.

## Inputs

- The feature name, if the designer gave it. If not, take it from the changed files.
- The front-end code in this repo, outside the `design/` folder. If you cannot tell where the UI code lives, ask once.

## Step 1: Read first

- `design/product/design.md`: read it once, all of it. Note its sections, its wording and the values it already lists.
- The git history of `design/product/design.md`: the last commit that changed it is your starting point. Everything in the UI code after that commit may be new.
- `design/features/<name>/spec.md`: only to understand the feature, not to judge the code.

If `design.md` is empty or only has placeholders, say so. Do not invent a design language from nothing. Offer to write a first version from the UI code, and wait for a yes.

## Step 2: Find what changed in the UI

- List the files that changed in the repo since that commit, outside `design/`, and keep only the UI ones: components, styles, theme and token files, icons, fonts, layout and screen files.
- Ignore everything that is not visible to the user: logic, API calls, tests, build files, copy changes.
- Read only those files. Do not read the whole code base.

## Step 3: Decide what matters for design.md

A change belongs in `design.md` only if it is a lasting rule of the design language, not a detail of one screen. For example:

- A new or changed token: colour, type style, spacing, radius, shadow, motion.
- A new component, or a new variant or state of a component that other features can reuse.
- A new pattern: how lists, forms, empty states, errors or navigation work.
- A rule that was broken: the code now does something `design.md` says never to do.

Leave out: one-off layout tweaks, a value used in only one place, anything the designer has not shipped.

If nothing qualifies, do not edit the file. Say "design.md is still correct" and why.

## Step 4: Update

- Edit `design/product/design.md` directly, in place, without asking first.
- **Exception:** if the changes are serious or many (for example, several new sections, or any change to a rule the designer already wrote), do not edit yet. Show the designer the list of planned changes and wait for a yes. Use the same sections and the same wording style it already has.
- Change only what the code shows. Keep every line the designer wrote that the code does not contradict.
- Do not delete a rule because the code does not use it yet. List it in your reply as "not seen in the code" and let the designer decide.
- Where the code and `design.md` disagree and you cannot tell which is right, do not choose. List it in your reply.
- Never invent a name, a value or a reason. Take names and values from the code, and write "TBD" where the code does not say.

## Step 5: Check

- [ ] Every line you added or changed comes from a UI file you read.
- [ ] No line you added is only about one screen.
- [ ] Nothing the designer wrote was removed without being listed in the reply.

## Step 6: Tell the designer

Reply in a few lines, in the designer's language:

- What you changed in `design.md`, one line for each change, with the file in the code it came from.
- What you found but did not change, and why.
- Or: "design.md is still correct", with the one-line reason.

Do not commit or push. The designer commits `design.md` together with the front-end push.
