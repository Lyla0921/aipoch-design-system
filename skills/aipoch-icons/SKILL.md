---
name: aipoch-icons
description: Select, place and review consistent UI icons for AIPOCH websites, Open-Science Team interfaces and related layouts. Use when adding action icons, fixing icon alignment or inconsistent weights, or preparing SVG handoff. Preserve the target project's icon components and approved Figma examples; logos and architectural illustrations belong to their own systems.
---

# AIPOCH Icons

Help the user obtain a consistent, usable icon treatment in the requested layout. This guidance is derived from the current AIPOCH Icon System. The existing gallery still needs source review; these instructions do not approve every legacy icon or define a new brand illustration style.

## Start with the actual project

Inspect the target component and adjacent icons before choosing a treatment. Use the supplied Figma node, existing project icon component and installed icon package as the local source. AIPOCH Website and Open-Science Team have separate component specifications; shared icon guidance does not make their button sizes or states interchangeable.

The current Icon System describes a Lucide-style outline family: a 24 × 24 source canvas, stroke width 2 in SVG coordinates, rounded ends and joins, and no general fill. Treat these as the source asset baseline. The displayed icon size is set by its component, not automatically 24 CSS pixels everywhere.

The current gallery includes custom names and per-icon scale/offset adjustments. These are legacy implementation details, not verified Lucide originals or approved optical rules. Preserve a target component that already works; do not propagate those adjustments to new icons without checking the source and comparing the result.

## Choose a meaningful icon

1. Identify the action or object: search, download, external link, disclosure, navigation, status, or a named entity.
2. Reuse the target project's matching icon component. If absent, find the corresponding icon in the same library and verify its actual name in the installed version or official catalogue.
3. Reuse the real SVG or package export. Do not approximate common icons with emoji, text characters or newly drawn paths.
4. Keep the meaning stable across the project. A chevron expands content; an arrow indicates direction; an external-link mark signals a new destination. Avoid adding an icon when its text label already does all the work.

Logos, including GitHub and model-provider marks, use the brand's supplied artwork or the project's approved brand asset. Do not invent a Lucide-style replacement for a brand mark.

Read [references/usage.md](references/usage.md) when selecting between similar meanings or reviewing an icon in context.

## Match the layout

- Preserve the source viewBox and internal geometry. Size the outer SVG or icon component to the target layout and prevent unintended flex shrinking.
- At the default 24px display size, a 2-unit stroke renders at approximately 2 CSS pixels. At 16px it scales to approximately 1.33px. Do not confuse source stroke units with fixed rendered thickness. Follow the project's established scaling mode consistently; do not add non-scaling strokes to only some icons.
- Use the target component's existing icon box, text gap and hit area. If it has no specification, propose the missing values explicitly rather than declaring a new global token.
- Use the component's text or semantic color through currentColor in code. For a standalone SVG handed to a design tool, resolve the intended color when inheritance is unavailable.
- Compare the icon with its immediate neighbours at the actual display size. Check density, apparent weight and centering before changing paths. Prefer a better-fitting icon over arbitrary internal scaling.
- Match the light, dark, hover, focus and disabled treatment of the surrounding component. Do not add yellow, filled variants or bounce effects just to make icons more noticeable.

## Make the control understandable

For an icon beside a visible action label, avoid duplicating that label in assistive text. For an icon-only button, give the button an accessible name and a visible keyboard focus state. Preserve a usable hit area independently of the glyph size; follow the target platform's existing control specification.

Use native buttons for actions and anchors for real destinations. A tooltip may explain a control, but should not be its only accessible name. Do not make a decorative or static preview look clickable.

Animate icons only when motion explains an actual state, such as loading. Respect reduced-motion preferences and keep the state understandable without movement.

## If the library has no suitable icon

First check whether a text label, an existing category symbol, or an approved brand asset communicates the concept more clearly. Do not turn a 16–24px control into a miniature architectural illustration.

When the user specifically needs a new custom icon, consult the official Lucide design language and design specification linked in [references/usage.md](references/usage.md), and use the available design workflow to create an editable vector. Compare it beside existing icons at the intended sizes. Present it as a custom draft, with its source and intended use, rather than claiming it belongs to the official library.

## Deliver and check

Return the change in the format the user needs: a reused Figma component, a verified code import, or an SVG asset. Name the source icon and library/version when available. Keep required third-party attribution with distributed assets.

For a layout change, inspect the affected row or control in context; test its action only if behaviour changed. For a new icon or source replacement, compare representative small and default sizes and check that strokes are not clipped. Do not re-render the whole site for a single straightforward icon substitution.

Mention unresolved source mismatches or proposed sizes briefly. Do not silently redesign unrelated icons, the product component library or the site's deployment.
