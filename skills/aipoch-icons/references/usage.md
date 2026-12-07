# Selection and review examples

These are interpretation examples, not a newly approved component catalogue. Verify the export name in the target project's icon version.

| User intent | Candidate meaning | Check in context |
| --- | --- | --- |
| Search a catalogue | Search / magnifier | Keep the existing search field's size and padding. |
| Download SVG | Download | The destination must return the actual file; retain a format label. |
| Open the source Figma file | External link | Use the real destination and describe it in the link text. |
| Expand a section | Chevron down | Reflect the expanded state; do not substitute a navigation arrow. |
| Close a dialog | X / close | Name the button “Close”; preserve the dialog's existing control area. |
| Copy code | Copy | Confirm completion with text or a state update; the icon alone is insufficient. |
| New research-specific action | Existing category icon plus an explicit label | A familiar icon with a clear label may work better than a novel pictogram. |

## Concrete workflow examples

**“Add a download icon to this website button.”**
Find its current Figma/code button component and its leading-icon slot. Reuse the project's Download asset at the component's existing size. Preserve label, padding and download behaviour. Check the icon and label together.

**“The arrows look different in thickness.”**
Compare their library source, viewBox, displayed size, stroke value, internal transforms and any non-scaling-stroke setting. Fix the differing cause. Do not compensate by adjusting each icon until the screenshot looks approximately similar.

**“Create a scientific workflow icon in our style.”**
Clarify whether this is a compact UI control or an illustration only if the target context does not establish it. Search the existing family for the concept first. When a new symbol is necessary, create a custom draft, keep the underlying construction compatible, and review it alongside adjacent icons at the final size.

## Sources and what to take from them

Reviewed 2026-12-07. Community examples are workflow references, not AIPOCH policy or official Lucide recommendations.

- [Icon System Skill — bilioveloso](https://github.com/bilioveloso/icon-system-skill/blob/main/SKILL.md): demonstrates organizing decisions around library selection, size, color, optical alignment and motion. Do not import its cross-skill dependencies, visual archetypes, or font-to-library switches into AIPOCH. Some sample CSS has invalid spaces in unit values, so it should not be copied directly.
- [Icon Library — lukaskellerstein](https://github.com/lukaskellerstein/claude-my-marketplace/blob/main/plugins/media-plugin/skills/icon-library/SKILL.md): demonstrates the practical sequence from user meaning to a named asset and then into a design or implementation. For AIPOCH, use the existing project's library and verified version rather than automatically switching libraries or fetching an unpinned latest asset.
- [Lucide design language](https://lucide.dev/contribute/icons/design-principles): primary visual reference for custom icon construction, including the canvas, strokes, spacing, simplicity and optical balance.
- [Lucide design specification](https://lucide.dev/contribute/icons/specification): consult the current complete specification when authoring a new compatible icon; verify the URL through the design-language page if it moves.
- [Lucide stroke width](https://lucide.dev/guide/lucide/basics/stroke-width): explains default stroke width and usage customization. Distinguish asset construction rules from component display settings.
- [Lucide icon catalogue](https://lucide.dev/icons/): verify names and candidate shapes before use.

Current local gallery baseline: Icon System → Lucide Core, 24 × 24 source frame, 2-unit outline strokes. The gallery's custom geometry and optical adjustments still require source review before being treated as approved assets.
