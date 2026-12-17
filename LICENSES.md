# Asset and licence log

Budget is zero: every asset is self-made or CC0, one line per asset.

| Asset | Source | Licence | Added |
|---|---|---|---|
| `art/trucks/truck_torvan/truck_torvan_base.fbx` (Torvan body and wheels) | "Free Low Poly Vehicles Pack" by Raphael Gonçalves (Rgsdev), OpenGameArt (opengameart.org/content/free-low-poly-vehicles-pack): `Pickup/Pickup.fbx`. Repainted and baked to one vertex-colour surface in `scripts/truck_visual.gd` | CC0 (pack License.txt) | Dec 12, 2026 |
| `art/trucks/truck_brakka/truck_brakka_base.fbx` (Brakka body and wheels) | Same pack: `SUV/SUV.fbx`, treated the same way | CC0 (pack License.txt) | Dec 12, 2026 |
| `art/props/prop_palm/prop_palm_tall_base.glb` | "Nature Kit" (2.1) by Kenney, OpenGameArt (opengameart.org/content/nature-kit): `tree_palmTall.glb`. Baked to one vertex-colour surface and tinted in `scripts/track_builder.gd` | CC0 | Dec 12, 2026 |
| `art/props/prop_rock/prop_rock_d_base.glb` | "Nature Kit" (2.1) by Kenney, OpenGameArt (opengameart.org/content/nature-kit): `rock_largeD.glb`. Baked to one vertex-colour surface and tinted in `scripts/track_builder.gd` | CC0 | Dec 12, 2026 |
| `art/props/prop_stump/prop_stump_old_base.glb` | "Nature Kit" (2.1) by Kenney, OpenGameArt (opengameart.org/content/nature-kit): `stump_old.glb`. Baked to one vertex-colour surface and tinted in `scripts/track_builder.gd` | CC0 | Dec 12, 2026 |
| Fallback truck shapes (used if a model file is missing) | Built from primitives in `scripts/truck_visual.gd` | Own work | Dec 12, 2026 |
| First Loop track, walls, ramp, logs, start arch | Generated in `scripts/track_builder.gd` | Own work | Dec 12, 2026 |
| Leaf, fern, ground detail, smoke and shadow textures | Generated in code at startup | Own work | Dec 12, 2026 |
| Hop Hill track, hedges, ramps, rocks | Generated in `scripts/track_builder.gd` | Own work | Dec 12, 2026 |
| Switchback and Slip Run tracks, bridges, brake boards, mud, water | Generated in `tools/make_tracks.gd` and `scripts/track_builder.gd` | Own work | Dec 12, 2026 |
| Animal drivers (cheetah, tiger, panda, cat) | Built from primitives in `scripts/truck_visual.gd` | Own work | Dec 12, 2026 |
| Sounds: skid, nitro whoosh, landing thump, small hit, beeps, chimes | Synthesised in code at startup (`scripts/sfx.gd`) | Own work | Dec 12, 2026 |
| `audio/sfx/sfx_engine_low_loop.wav`, `_mid_loop`, `_high_loop` | "Racing car engine sound loops" by domasx2, OpenGameArt (opengameart.org/content/racing-car-engine-sound-loops): loop_0, loop_2, loop_5, converted to mono 22 kHz WAV with a 40 ms loop crossfade | CC0 | Dec 12, 2026 |
| `audio/sfx/sfx_surface_water_loop.ogg`, `sfx_splash_a.ogg`, `sfx_splash_b.ogg` | "40 CC0 water / splash / slime SFX" by rubberduck, OpenGameArt (opengameart.org/content/40-cc0-water-splash-slime-sfx): loop_water_01, splash_03, splash_08 | CC0 | Dec 12, 2026 |
| `audio/sfx/sfx_mud_a.ogg`, `_b`, `_c` | "25 CC0 mud SFX" by rubberduck, OpenGameArt (opengameart.org/content/25-cc0-mud-sfx): mud_03, mud_10, mud_17 | CC0 | Dec 12, 2026 |
| `audio/sfx/sfx_impact_log.ogg` | "100 CC0 SFX" by rubberduck, OpenGameArt (opengameart.org/content/100-cc0-sfx): hit_02 | CC0 | Dec 12, 2026 |
| `audio/sfx/sfx_impact_wall.ogg` | "Crash Collision" by qubodup, OpenGameArt (opengameart.org/content/crash-collision) | CC0 | Dec 12, 2026 |
| `audio/sfx/sfx_amb_jungle_loop.ogg` | "Swamp Environment Audio" by lokif, OpenGameArt (opengameart.org/content/swamp-environment-audio): 40 s cut from 0:30, crossfaded into a loop | CC0 | Dec 12, 2026 |
| `audio/sfx/sfx_amb_bird_a.ogg`, `_bird_b`, `_frog`, `_cricket` | "Bird, cricket, frog and mosquito sounds" by AJ, OpenGameArt (opengameart.org/content/birdcricketfrog-and-mosquito-sounds) | CC0 | Dec 12, 2026 |
| `audio/music/music_race_loop.ogg`, `music_menu_loop.ogg` (jungle race loop and the Home theme; the Home theme rewritten with its own melody Dec 17; Step 66, Dec 17: both re-arranged as punchy electronic for teens, the race loop with a new hook of our own) | Composed and synthesised from sine, saw, pulse and noise waves by `tools/make_music.py` (no samples, no third-party audio, no melodies taken from other works) | Own work | Dec 14, 2026 (Dec 17) |
| `audio/music/music_race_icy_loop.ogg`, `music_race_dirt_loop.ogg` (Icy road and Dirt road race loops) | Composed and synthesised by `tools/make_music.py` (no samples) | Own work | Dec 15, 2026 |
| `audio/sfx/sfx_finish_win.ogg`, `sfx_finish_place.ogg` (finish jingles, longer from Dec 17) | Composed and synthesised by `tools/make_music.py` (no samples) | Own work | Dec 14, 2026 (Dec 17) |
| `audio/sfx/sfx_race_start.ogg` (countdown music) | Composed and synthesised by `tools/make_music.py` (no samples) | Own work | Dec 17, 2026 |
| App icon `icon.svg` | Drawn by hand in SVG | Own work | Dec 12, 2026 |
| App icons `art/app/app_icon_144/180/512.png` | Rendered from `icon.svg` | Own work | Dec 13, 2026 |
| UI font | Godot's built-in default font (Open Sans) | OFL 1.1, ships with Godot | Dec 12, 2026 |
| Godot Engine 4.8 runtime | godotengine.org | MIT | Dec 12, 2026 |

Third-party files in the build are the CC0 truck models, nature-kit props and sounds listed above (no attribution required; credited here anyway). No third-party textures or music are in the build; the music is our own.
