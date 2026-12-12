Snow Tiles
16 original 16x16 snow tiles, drawn in code (CC0). Palette: 16 colours. Version 1.1 (12 Dec 2026): redrawn with shading, textures and real terrain transitions.

Files:
- tiles/: 16px PNG per tile
- sheet-16.png: 128x32 sheet, 8 columns x 2 rows, row-major in the order below
- preview.png: sheet at 4x for a quick look
- mockup.png: a sample map built only from these tiles, at 4x
- manifest.json, LICENSE.txt, tiles-snow.zip

How the tiles fit together:
- ground_a, ground_b, ground_c, path and water_or_ice tile seamlessly in every direction, and all ground-type tiles share one base texture, so you can mix them freely.
- edge_n/e/s/w are snow tiles whose named side runs into the packed icy path. Put edge_n directly below a row of path tiles, edge_s directly above, edge_w to the right of a path column and edge_e to the left. corner_in joins edge_n and edge_w.
- Props, detail_a and drift_or_patch are transparent overlays: place them on top of a ground tile. Light comes from the top-left.
- Not included: outer corners and a full 47-tile autotile set.

| Tile | 16px | Notes |
| --- | --- | --- |
| ground_a | tiles/ground_a.png | snow |
| ground_b | tiles/ground_b.png | snow, grass and twig |
| ground_c | tiles/ground_c.png | snow, pebble and hollows |
| path | tiles/path.png | packed icy path, footprints |
| edge_n | tiles/edge_n.png | snow with packed icy path along the north side |
| edge_w | tiles/edge_w.png | snow with packed icy path along the west side |
| edge_e | tiles/edge_e.png | snow with packed icy path along the east side |
| edge_s | tiles/edge_s.png | snow with packed icy path along the south side |
| prop_tall | tiles/prop_tall.png | snowy pine |
| prop_round | tiles/prop_round.png | snow-capped holly bush |
| prop_rock | tiles/prop_rock.png | snow-capped boulder |
| prop_log | tiles/prop_log.png | snow-covered log |
| detail_a | tiles/detail_a.png | holly sprigs (overlay) |
| water_or_ice | tiles/water_or_ice.png | frozen pond |
| drift_or_patch | tiles/drift_or_patch.png | snow drift (overlay) |
| corner_in | tiles/corner_in.png | packed icy path along the north and west sides (joins edge_n and edge_w) |

Deterministic: the generator (scripts/tiles-family-gen.mjs) writes the same bytes on every run.
