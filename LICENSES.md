# Asset and licence log

Budget is zero: every asset is self-made or CC0, one line per asset.

| Asset | Source | Licence | Added |
|---|---|---|---|
| All 14 cars at final art (bodies, cab glass, lamps, wheels, far versions; 12 body styles), `scripts/hero_truck.gd` and `scripts/art_kit.gd`; replaces the Torvan and Brakka CC0 model files ("Free Low Poly Vehicles Pack" by Rgsdev, CC0: `Pickup.fbx`, `SUV.fbx`), which are removed from the build | Modelled in code from our own lineup sheet (step 69): no downloaded model, no real maker's design | Own work | Dec 17, 2026 |
| Six slick cars (Nyx, Zenko, Solstra, Vexa, Ember, Jadeo: bodies, decals, neon trim, glowing rims, far versions), `scripts/slick_car.gd` | Modelled in code (step 79) on the final-art kit; no downloaded model, no real maker's design or logo | Own work | Dec 18, 2026 |
| `art/props/prop_palm/prop_palm_tall_base.glb` | "Nature Kit" (2.1) by Kenney, OpenGameArt (opengameart.org/content/nature-kit): `tree_palmTall.glb`. Baked to one vertex-colour surface and tinted in `scripts/track_builder.gd` | CC0 | Dec 12, 2026 |
| `art/props/prop_rock/prop_rock_d_base.glb` | "Nature Kit" (2.1) by Kenney, OpenGameArt (opengameart.org/content/nature-kit): `rock_largeD.glb`. Baked to one vertex-colour surface and tinted in `scripts/track_builder.gd` | CC0 | Dec 12, 2026 |
| `art/props/prop_stump/prop_stump_old_base.glb` | "Nature Kit" (2.1) by Kenney, OpenGameArt (opengameart.org/content/nature-kit): `stump_old.glb`. Baked to one vertex-colour surface and tinted in `scripts/track_builder.gd` | CC0 | Dec 12, 2026 |
| Animal drivers at final art (all six: racing suit, open-face helmet, faces, arms on the wheel), `scripts/hero_truck.gd` | Built from primitives in code (step 69) | Own work | Dec 17, 2026 |
| Four glossy 3D drivers (Kiro, Pepper, Bix, Lumi) seated in every car with five faces each (`scripts/driver_model.gd`, `scripts/driver_seat.gd`), and their 20 portraits `art/drivers/driver_<kind>_{icon,cheer,angry,scream,sad}.png` rendered from those models by `tools/driver_icons.gd`; replace the step 69 helmeted animals | Built from primitives in code (step 86); no download | Own work | Dec 18, 2026 |
| Grudge Crew villain drivers (Vex, Krag, Rook) for the 8-truck races (`scripts/villain_model.gd`, seated by `scripts/driver_seat.gd`), and their 15 portraits `art/drivers/driver_{hyena,croc,raven}_{icon,cheer,angry,scream,sad}.png` rendered from those models by `tools/driver_icons.gd` | Built from primitives in code (step 95); no download | Own work | Dec 18, 2026 |
| Jungle temple look (Toad Gate, start lamps, ruins, stone toad, rope bridge, arrow boards, confetti), `scripts/temple_look.gd` | Built from primitives and shaders in code (step 96); no download | Own work | Dec 18, 2026 |
| Ice crystal look (crystal gate, braziers, icicle cave, frozen waterfall, rainbow ice bridge, arrow boards), `scripts/frost_look.gd` | Built from primitives and shaders in code (step 97); no download | Own work | Dec 18, 2026 |
| Vex's fake crate (green-banded crate with a red paw), `scripts/race_items.gd` | Built from primitives in code (step 98); no download | Own work | Dec 18, 2026 |
| Drift corner signs, apex markers and mud bogs (`scripts/drift_corners.gd`), lane split boards (`scripts/road_extras.gd`), the ELIMINATION button icon (`scripts/track_pick.gd`) | Built from primitives in code (step 99); no download | Own work | Dec 18, 2026 |
| The drivers' hop-in (`scripts/driver_hop.gd`) and their voices for angry, scream and sad (`Sfx` `v_angry`, `v_scream`, `v_sad`) with their lines (`data/voices.gd`) | Built in code (step 88): the hop from the driver models, the voices synthesised from a buzz through two vowel filters; no samples or recorded voices | Own work | Dec 18, 2026 |
| Final art on all 8 tracks: clay, gravel, packed-snow and ice road textures, jungle, snow and dry-grass ground, mossy and sandstone rock, tree-canopy texture (`scripts/track_art.gd`, baked to `art/textures/tex_track_final/`), bend kerbs and tree crowns (`scripts/track_builder.gd`) | Painted in code at load (step 69): no downloaded images | Own work | Dec 17, 2026 |
| Dirt stadium textures: rutted dirt road, arena floor, dirt berm, crowd, and an atlas of banners with 12 made-up sponsor names, the big-screen picture, chequer and steel (`scripts/stadium_art.gd`, baked to `art/textures/tex_stadium/`); stands, masts, gantry and lanes in `scripts/stadium_look.gd` | Painted and modelled in code (step 89); no downloaded images, no real brand names or logos | Own work | Dec 18, 2026 |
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
| UI fonts `art/fonts/font_lilita_one/font_lilita_one_regular.ttf` (headings, buttons, race text) | "Lilita One" by Juan Montoreano, Google Fonts repository (github.com/google/fonts/tree/main/ofl/lilitaone): LilitaOne-Regular.ttf; licence text in the same folder (`OFL.txt`) | SIL OFL 1.1 | Dec 18, 2026 |
| `art/fonts/font_fredoka/font_fredoka_variable.ttf` (all other UI text, weights 600 and 700) | "Fredoka" by The Fredoka Project Authors, Google Fonts repository (github.com/google/fonts/tree/main/ofl/fredoka): Fredoka[wdth,wght].ttf; licence text in the same folder (`OFL.txt`) | SIL OFL 1.1 | Dec 18, 2026 |
| Fallback UI font | Godot's built-in default font (Open Sans), used only if the fonts above fail to load | OFL 1.1, ships with Godot | Dec 12, 2026 |
| Godot Engine 4.8 runtime | godotengine.org | MIT | Dec 12, 2026 |

Third-party files in the build are the CC0 nature-kit props and sounds listed above (no third-party car models since step 69) (no attribution required; credited here anyway). No third-party textures or music are in the build; the music is our own.
