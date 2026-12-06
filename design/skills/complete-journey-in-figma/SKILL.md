---
name: complete-journey-in-figma
description: Complete a journey's hi-fi design in Figma from its spec.md and the PRD, starting from the designer's own screens. Use when the designer shares a Figma link and asks to finish a journey (e.g. J3).
---

# complete-journey-in-figma

Finish the design of one journey in Figma. The designer has drawn a few key screens; you fill in every other screen and state, in the same visual language.

## Inputs

- A Figma link to the designer's section for the journey.
- The journey's spec: `design/features/<journey>/spec.md` and `strings.json` (stories, acceptance checks, States table, strings).
- The PRD set for rules and edge cases: `design/product/product-prd.md`, `design/product/user-journey-map.md`, and a module feature list if there is one.
- The look of the product: `design/product/design.md` and the design system links in `design/product/design-system/figma.md`.

Load the `figma:figma-use` skill before any `use_figma` call.

## Work cheaply

- Read each source once. Never re-read the same file, node or screenshot.
- Inspect the designer's section once, and note the components, sizes, colours, spacing and type you will reuse.
- Write one helper script for repeated patterns (a screen shell, a message/status screen, an annotation) and reuse it for every similar frame. Do not hand-build similar frames one by one.

## Step 1: Duplicate

- Duplicate the designer's section and work only on the copy, placed right under the original. Never edit the original.

## Step 2: List the screens

- From the spec's States table, stories and checks, plus PRD edge cases, list every screen the journey needs: main path, error, empty, loading, long text, RTL, special cases (for example a long absence, a wrong PIN, opening from a notification).
- Mark which screens the designer already made and which are new.

## Step 3: Build

- Follow the designer's visual language exactly.
- Font: Vazirmatn on every text layer.
- Reuse existing components and instances as much as possible (header, cycle, buttons, icons). Build new pieces only when nothing fits, and say so in an annotation.
- If a component lacks a needed variant, use the closest variant and note the gap in the annotation and in your reply.
- UI copy in Persian, RTL, from `strings.json`, in the tone of the designer's screens (usually casual), not the formal tone of the spec.

## Step 4: Layout and names

- Put similar screens side by side in one row: one row for message and status screens, one for passwords/lock, one for calendars, one for cycle/home screens, one for notifications, and so on.
- No text labels above screens. The only label is the frame name, in English, like `J3-07 App lock - wrong PIN`.

## Step 5: Annotations

- Use Figma's native annotations. Rewrite the designer's old annotations where needed and add only the ones that are needed: Development, Interaction, Accessibility, Content.
- Do not design connectivity states: no offline, no internet, connecting or reconnecting screens, banners or toasts. Remove them from the spec too (States table, stories, checks, strings).
- Never leave a question open at this stage. Where the spec or PRD does not decide something, pick a sensible default yourself, apply it in the design, and state it in the annotation as the decision (for example «تصمیم: ...»). Do not use «فرض» or «سؤال باز» wording.

## Step 6: Update the spec

- Open `design/features/<journey>/spec.md`: empty the Open questions table (write "None" plus one line) and add every default you chose to the Decisions table, with the date, "Design stage default" as decider, and the related story IDs.
- Make `strings.json` and the Strings used table match the final Persian copy in Figma (casual tone), including keys for every new screen and state. Keep keys unique across journeys.
- Add the new section's link to the "Links" section of `design/features/<journey>/README.md`.
- Before editing a screen or spec that already exists, check it is still there: the designer may be editing the file at the same time, so frames can move or disappear. Ask once if frames you built have vanished; do not silently rebuild.

## Step 7: Tell the designer

Reply in Persian, in a few lines: the link to the new section, how many screens (theirs vs new) grouped by row, any component gaps, and the defaults you chose (one line each), plus a map from screens to story IDs so coverage is visible.