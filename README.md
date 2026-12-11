Snow Tiles
16 original 16x16 snow tiles, drawn in code (CC0). Palette: 16 colours.

Files:
- tiles/: 16px PNG per tile
- sheet-16.png: 128x32 sheet, 8 columns x 2 rows, row-major in the order below
- preview.png: sheet at 4x for a quick look
- manifest.json, LICENSE.txt, tiles-family.zip

Notes: edge and corner tiles are simple borders, not seamless autotile transitions. The snow ground and snowdrift may be close in colour at 100%.

| Tile | 16px | Notes |
| --- | --- | --- |
| ground_a | tiles/ground_a.png | ground |
| ground_b | tiles/ground_b.png | ground |
| ground_c | tiles/ground_c.png | ground |
| path | tiles/path.png | packed ice |
| edge_n | tiles/edge_n.png | edge |
| edge_w | tiles/edge_w.png | edge |
| edge_e | tiles/edge_e.png | edge |
| edge_s | tiles/edge_s.png | edge |
| prop_tall | tiles/prop_tall.png | pine |
| prop_round | tiles/prop_round.png | snow mound |
| prop_rock | tiles/prop_rock.png | rock |
| prop_log | tiles/prop_log.png | ice log |
| detail_a | tiles/detail_a.png | sparkle |
| water_or_ice | tiles/water_or_ice.png | frozen pond |
| drift_or_patch | tiles/drift_or_patch.png | snowdrift |
| corner_in | tiles/corner_in.png | inner corner |

Rebuild: node scripts/tiles-family-gen.mjs snow
Deterministic: each tile's seed comes from its name, so reruns give the same output.
