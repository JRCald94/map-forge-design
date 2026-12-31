# Map Forge — 3D Tactical Map Editor

**Independent product design and AI-assisted development | Work in progress**

## Product problem
Tabletop game masters need to create playable environments quickly. Map editors that require every terrain block or decorative element to be placed manually impose substantial preparation work. Map Forge explores a pixel-styled 3D editing workflow that can serve as a standalone tactical board or integrate with a roleplaying system.

## My contribution
I define product requirements, interaction behavior, procedural generation rules, reusable structures and the criteria used to validate AI-generated implementations. I investigate competing tools and iterate on usability and defects. Code implementation is AI-assisted.

## Functional design
| Capability | Design requirement |
|---|---|
| Terrain editing | Place, fill and remove blocks at a selected elevation; vertical fill begins at the clicked Z level. |
| Contextual tools | Matching fill and remove shortcuts; commands should behave consistently across tools. |
| Occlusion handling | Apply transparency to geometry obstructing the relevant view. |
| Chisel Block | Reusable shapes support custom models. |
| Structures | Reusable components for repeated elements such as columns and arches. |
| Procedural environments | Generation follows constraints for shape, dimensions, materials, connectivity and placement. |
| Structured map data | Import/export through explicit JSON contracts to support reuse and integration. |

## Example: procedural vessel requirements
The marine environment generator has design constraints including vessel type (caravel, merchant vessel, wreck), dimensions, odd widths, number of decks and masts, and vessel condition. An open-sea or shoal environment changes surrounding placement. Hull geometry must follow the vessel profile. Spawn markers represent players, enemies and events. Gangways are conditional.

Example generator input:

~~~json
{"type":"merchant","length":17,"width":7,"decks":1,"masts":2,"environment":"open_sea","condition":"intact"}
~~~

## Acceptance and regression tests
| Test | Expected behavior |
|---|---|
| Fill from an elevated cell | Only the requested vertical interval changes; lower empty cells are preserved. |
| Remove from selected Z | Uses the same axis and shortcut semantics as fill. |
| Reveal occluded cells | Non-obstructing blocks remain opaque. |
| Generate vessel | Hull shape, width, deck and mast constraints are respected. |
| Reuse structure | Repeated applications preserve the component geometry. |
| Export and import | Valid geometry and metadata survive the round trip. |

## Product principles
Reduce setup friction; prioritize a legible editing interaction over visual realism; make structural components reusable; and maintain explicit acceptance criteria before expanding functionality.

