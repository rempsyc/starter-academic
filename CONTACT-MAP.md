# Pavilion U contact maps

This checkout maintains two Pavilion U maps, each in English and French.
The personal Contact pages use `office-map.svg`, which directs visitors to
U-1053. SAGE Lab can embed `pavilion-u-visitor-map.svg`, which also labels the
meeting room and student office. Keep the public paths stable for embeds.

- English: [pavilion-u-visitor-map.svg](https://remi-theriault.com/contact/pavilion-u-visitor-map.svg)
- French: [pavilion-u-visitor-map.svg](https://remi-theriault.com/fr/contact/pavilion-u-visitor-map.svg)

Both map versions live together in `content/en/contact/` and
`content/fr/contact/`. If a route or the building layout changes, update both
map versions in both languages.
The `content.office_map` and `content.office_map_alt` fields in each `contact.md`
are rendered by `layouts/partials/widgets/contact.html` after the written contact
details and before the existing interactive campus map.
The optional `content.campus_route_map` and `content.campus_route_label` fields
add a link below the office map. The linked `pavilion-u-campus-route.svg`
shows the outdoor walk from the cafeteria to the left-hand wing entrance.
Both right-hand doors are marked closed due to construction.

## Editing

These SVGs are the editable originals and the website assets; no image generation
or external graphics library is needed. Open them in a vector editor or edit their
XML. Keep building geometry and the route identical in both language versions.
Translate the entrance label, the small not-to-scale caption, the SVG title and
description, and the image alternative text in each `contact.md`.

- `base-map` contains the corridor geometry and the `building-footprint` traced
  from the map-view reference. The footprint also clips the interior and office
  highlight to the exterior walls.
- `street` positions rue Notre-Dame separately from the building. Keep a visible
  gap between its edges and the building outline.
- `green-route` contains the white route backing, green dashed path, and office
  highlight. Hide this group for a black-and-white base. Update both copies of the
  route path when changing the route.
- `blue-route` shows the approach from the cafeteria. The stairs are immediately
  on the right at the lower-wing entrance. After descending one floor, the blue
  line joins the green route inside the Notre-Dame entrance hall. The route
  geometry is approximate.
- `labels` contains the entrance and office callouts and the schematic caption.

The footprint follows the owner-supplied Google Maps map-view screenshot. The
connecting passage follows the owner’s walkthrough and photos. Office geometry
comes from the privately supplied corridor plan;
other occupants' names and the private original are not included. This is a
schematic visitor map, not a measured floor plan or emergency evacuation plan.
Distances and the entrance connection remain approximate.

The corridor PDF covers only the first offices, not the entire wing. An
owner-supplied exterior photo identifies U-1053 near the beginning of the longer
corridor. The drawing shows nine regular bays on each side. Both rows begin
at the wall junction beyond the stairs, and the upper row reaches farther
into the wing. U-1040, the SAGE Community meeting room, is the ninth door on
this side. The tenth upper-side door opens into U-1032, the student office,
from the same side of the main hall as the other upper offices. The hall turns
across the far corner. Room widths are approximate.

The walkthrough step counts are 7 for the entrance hall, 23 for the first
hallway, 8 for the stair landing and 46 for the full office hallway. Use these
to compare segment lengths. The green path ends at U-1053 before the far end.

Written directions live in `config/_default/params.toml` (English) and
`config/_default/languages.toml` (French). Keep them aligned with the maps:
Notre-Dame entrance, both sets of vestibule doors, immediate left after the inner
doors, door into the small landing, then the door on the left into the office
corridor, with U-1053 on the right. The route stays on the same storey. Walkthrough
photos and video establish this sequence.

## Checking changes

Run `preview.ps1`, then inspect `/contact/` and `/fr/contact/` at desktop and phone
widths. Check the street/building gap, the highlighted office and both image links.
Use `.tools/hugo/hugo.exe` for build checks. Keep SVGs self-contained and avoid
requiring Hugo features newer than the deployment-pinned Hugo 0.80.0.
