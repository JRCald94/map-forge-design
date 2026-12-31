# Map Forge — 3D Tactical Map Editor

**Independent product design and AI-assisted development | Work in progress**

## Product problem
Tabletop game masters need to create playable environments quickly. Map editors that require every terrain block or decorative element to be placed manually impose substantial preparation work. Map Forge explores a pixel-styled 3D editing workflow that can serve as a standalone tactical board or integrate with a roleplaying system.

## My contribution
I define product requirements, interaction behavior, procedural generation rules, reusable structures and the criteria used to validate AI-generated implementations. I investigate competing tools and iterate on usability and defects. Code implementation is AI-assisted.

## Functional design
| Capability | Design requirement |
|---|---|
| Terrain editing | Place, fill and remove blocks at a selected elevation; vertical fill begins at the clicked Z level, not the bottom of the map. |
| Contextual tools | Matching fill and remove shortcuts; commands should behave consistently across tools. |
| Occlusion handling | Transparency should reveal geometry obstructing the relevant view, without hiding unrelated blocks. |
| Chisel Block | Reusable shapes allow custom models rather than restricting objects to cubes. |
| Structures | Reusable components for repeated elements such as columns and arches. |
| Procedural environments | Generation follows constraints for shape, dimensions, materials, connectivity and placement, rather than producing generic rectangular platforms. |
| Structured map data | Import/export through explicit JSON contracts to support reuse and integration. |

## Example: procedural vessel requirements
The marine environment generator has design constraints including vessel type (caravel, merchant vessel, wreck), dimensions, odd widths, number of decks and masts, and vessel condition. An open-sea or shoal environment changes surrounding placement. A hull must be recognizable as a vessel, not a rectangular platform or stone wall. Spawn markers represent players, enemies and events. Gangways are conditional.

Example illustrative input for a generator contract (not an exported production map):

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

## Repository scope
This repository documents functional design and QA of the independent project. The original application source and assets are not included in this publication; this is a product-design case study, not a downloadable build. The example contract above is illustrative.
