---
name: complete-design-in-figma
description: Complete a journey's hi-fi design in Figma from its spec.md and the PRD, starting from the designer's own screens. Use when the designer shares a Figma link and asks to finish a journey (e.g. J3).
---

# complete-design-in-figma

Finish the design of one journey in Figma. The designer has drawn a few key screens; you fill in every other screen and state, in the same visual language, using the design system.

## Rules that never change

- **Do not change the spec.** Never edit `spec.md` or `strings.json`. They are the source; the design follows them. If you think the spec is wrong or missing something, say so in your reply and leave the file alone.
- **Follow the spec.** Every state, flow, step and variant in the spec is designed. Do not leave one out, and do not design one that is not in the spec.
- **Use the design system.** Use its components, variables and tokens for everything. Never put a raw value (a hex colour, a pixel size, a font size) in a design when a variable or token exists. Follow the design system as far as you can. Only when something truly cannot be done with it, in a real edge case, leave it out or use the closest option and tell the designer, so they can solve it themselves.
- **Never edit the designer's original frames.**

## Inputs

- A Figma link to the designer's section for the journey.
- The journey's spec: `design/features/<journey>/spec.md` and `strings.json` (stories, acceptance checks, States table, strings).
- The PRD set for rules and edge cases: `design/product/product-prd.md`, `design/product/user-journey-map.md`, and a module feature list if there is one.
- The look of the product: `design/product/design.md` and the design system links in `design/product/design-system/figma.md`.

Load the `figma:figma-use` skill before any `use_figma` call.

## Work cheaply

- Read each source once. Never re-read the same file, node or screenshot.
- Inspect the designer's section once, and note the components, variables and tokens you will reuse.
- Write one helper script for repeated patterns (a screen shell, a message/status screen, an annotation) and reuse it for every similar frame. Do not hand-build similar frames one by one.

## Step 1: Duplicate

- Duplicate the designer's section and work only on the copy, placed right under the original.

## Step 2: List the screens

- From the spec's States table, stories and checks, plus the PRD edge cases, list every screen the journey needs: each state, each flow, each step and each variant the spec names.
- Mark which screens the designer already made and which are new.

## Step 3: Build

- Follow the designer's visual language and the design system.
- Reuse the design system's components as instances, and bind every fill, stroke, text style, spacing and radius to its variables and tokens. Check for raw values before you finish.
- If a component lacks a needed variant, use the closest variant. Tell the designer in your reply and in an annotation.
- UI copy in Persian, RTL, from `strings.json`, in the tone of the designer's screens. If a text you need is not in `strings.json`, write it in the same tone, and list it in your reply as missing from `strings.json`. Do not add it to the file.
- Do not design connectivity states (offline, no internet, connecting, reconnecting) unless the spec has them.

## Step 4: Name and arrange

- Give every frame in the section a meaningful English name, in this form: `J3-07 App lock - wrong PIN`. This includes the designer's own frames, in the copy.
- Lay out the new frames in the duplicated section by the flow the user goes through, so the order on the canvas follows the journey. Arrange the section's layout on that basis.
- Join the frames with black connector lines. The lines show the user's path from one frame to the next.
- No text labels above screens. The frame name is the only label.

## Step 5: Annotate

Use Figma's native annotations, on the frames, not as text layers. Write a medium amount: not none, and not on every element.

- Add an annotation where something is unclear, or where a developer needs to know something: a behaviour, a rule, a state that is not visible, an animation, a gap in the design system.
- Annotate new pieces you built because nothing fit, and every place you chose something the spec does not decide.
- Give every annotation the label "Note", in the annotation colour that is closest to the brand colour. Do not use other labels or colours.
- Length does not matter. What matters is that the annotation gets its content across, clearly.
- Rewrite the designer's old annotations in the same tone and structure as your new ones, so all annotations read as one set.
- Where the spec does not decide something, pick a sensible default, apply it, and state it as a decision in the annotation. Do not leave a question open in the design.

## Step 6: Check

- [ ] Every state, flow, step and variant in the spec has a frame.
- [ ] No raw colour, size or font value is left; everything is bound to the design system.
- [ ] Every frame has a meaningful name.
- [ ] `spec.md` and `strings.json` are untouched.
- Before you edit or add anything, check that the designer's frames are still there: the designer may be editing the file at the same time. Ask once if frames you built have vanished. Do not silently rebuild.

## Step 7: Tell the designer

Add the link to the new section to the "Links" section of `design/features/<journey>/README.md`. Then reply in a few lines, in the designer's language:

- The link to the new section, and how many screens there are (theirs and new), grouped by row.
- Where you could not follow the design system, and what you did instead.
- Texts missing from `strings.json`, and anything in the spec that looks wrong or incomplete.
- The defaults you chose (one line each).
- A map from screens to story IDs, so coverage is visible.
