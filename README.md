# Map Forge · 3D tactical map editor

![Isometric terrain with a stepped stone platform, grass, exposed soil and water. An outlined cell marks the current selection.](images/terrain.webp)

*Development build · Spanish interface · [Editing workflow](#editing-at-height) · [QA cases](#acceptance-and-regression-tests) · [Roleplaying integration](#roleplaying-integration)*

I designed Map Forge for game masters who need to build a playable scene and adjust it during a session. The board can stand on its own. My longer-term goal is to let a roleplaying system use the same scene without making the game master enter everything twice.

## Editing at height

![An orange cursor above the platform and translucent cells along the selected plane.](images/elevation.webp)

The orange outline marks a position in three dimensions. A small change to what “fill” means here can change the entire structure. Imagine building a bridge over water. If a vertical fill starts at the bottom of the map, it seals the opening under the bridge. My acceptance criterion is that the operation starts at the selected elevation and leaves cells outside the requested interval untouched.

<table>
<tr><td width="32%"><img src="images/tools.webp" alt="Map Forge editing palette with Replace selected and separate Blocks and Structures tabs"></td>
<td>

**Editing palette**

The panel groups placement, fill, removal, copying and replacement alongside spawn and event markers. The highlighted tool is *Reemplazar* (Replace).

The catalog separates individual blocks from reusable structures. This lets a game master work at the scale of a single tile or a repeated architectural element.

</td></tr>
</table>

## What happens when an import fails?

![Spanish import warning identifying instruction 13, an out-of-bounds shape and the dimensions to inspect.](images/import-check.png)

In this captured import, the editor identifies instruction 13 and points to the radius and endpoints of the offending shape. That gives the author a specific place to start troubleshooting a generated map.

## Roleplaying integration

The map data model separates reusable components, placement rules and saved map chunks. The design question is how to connect board positions and events to a rules system while keeping map editing independent. My [private combat assistant case study](https://github.com/JRCald94/JRCald94#combat-assistant) covers the rules-data side. A live connection between the two is not demonstrated here.

## My contribution
I define product requirements, interaction behavior, procedural generation rules, reusable structures and the criteria used to validate AI-generated implementations. I investigate competing tools and iterate on usability and defects. Code implementation is AI-assisted.

## Functional design requirements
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

Illustrative input for design review, not a tested import file.

~~~json
{"type":"merchant","length":17,"width":7,"decks":1,"masts":2,"environment":"open_sea","condition":"intact"}
~~~

## Acceptance and regression tests

These are expected outcomes for regression testing. The screenshots document a development build and do not establish that every test passes.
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

