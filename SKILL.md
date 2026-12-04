---
name: screen-layout-spec
description: Use when a brief, wireframe or approved visual direction needs a buildable specification for one responsive website or app screen.
---

# Screen layout spec

Write the specification in the user's language. Start with the user's primary task and a real piece of content that the layout must accommodate. Reuse an approved direction, existing components, breakpoints and design tokens when supplied. Read only the relevant screen and styles. If the brief leaves a reversible choice open, make a concrete proposal and label it as such.

## Specify the screen

1. **Frame and grid.** Name the dominant region and the reading order. Give the container width rule, outer gutters, column tracks and gaps. State which tracks grow, which have a minimum, and what happens to surplus width. For text-heavy views, specify the reading measure.
2. **Regions and anchors.** For each major region, identify its alignment edge, width and height behavior, and the control or content it belongs to. Locate page actions, item actions and navigation precisely. For sticky elements, name the scroll container, inset and boundary where sticking ends.
3. **Visual roles.** Specify the type size, weight and line height for each role actually present. Assign color tokens to surfaces, text, actions, selection and focus. Identify spacing, border and corner-radius values where they distinguish groups or controls. Prefer existing token names. Give proposed values and units for missing tokens.
4. **Responsive behavior.** Describe the first collision as width shrinks. Specify when columns reflow, what wraps or moves, and where the primary action goes. Derive a switch point from the space the content needs. Preserve a usable reading and keyboard order after reflow.
5. **Content stress.** Use the longest realistic label, a representative empty or error state, and enlarged text where relevant. Identify what can wrap or scroll and what must remain visible. Distinguish checks to perform from results actually observed.

## Deliver the handoff

Open with one sentence stating the screen's task. Follow with a compact region table covering wide layout, narrow layout and anchor or overflow behavior. List the shared dimensions and visual tokens once. End with two or three observable acceptance checks using actual labels or data. Keep routine inherited styles implicit. Deliver implementation only when requested.

For example, a comparison screen might need a 16rem filter rail, a 1.5rem gap, a 32rem comparison area and two 1rem gutters. Below the resulting 51.5rem minimum, move filters above the comparison and retain the selected count in the trigger. These numbers illustrate how to derive a threshold; choose dimensions again for the actual content.
