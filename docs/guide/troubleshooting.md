# Troubleshooting

| Problem | Check |
|---|---|
| `/fulkor_lib domain list` doesn't show it | File in `data/<ns>/fulkor_lib/domain/`? Valid JSON? `/reload` done? Datapack enabled (`/datapack list`)? |
| "No structure ..." | The .nbt is at `data/<ns>/structure/<path>.nbt` and the room in `rooms` is `<ns>:<path>` (no `.nbt`) |
| "Can't enter ..." when starting | The message names who and why: not a Genshin character, wrong origin, no entries left (with when it resets), can't pay |
| Drawing blocks can't be placed | The canvas cells must be air in front of a wall of `canvas_block`; check `canvas` / `facing` (the bottom-left cell as the players see it) |
| A floor never ends | With required objectives it ends when they're done (not when the waves are); without any, when the last wave is |
| Players spawn in a wall / outside | Positions are from the room's corner (A3); `y` 1 = standing on the bottom layer |
| Enemies spawn inside blocks | Same: check `spawn_points` (positions are from that floor's room corner) |
| `/fulkor_lib artifact sets` doesn't show it | File in `data/<ns>/fulkor_lib/artifact_set/`; the server log says why a file was skipped |
| A bonus does nothing | Pieces in the top row? Count is per set. Power id right and the power file loads (Apoli logs errors)? |
| "Only players of a party type that can do domains..." | Give the player `party_info` with `genshin` (or a type with `"domains": true`), or use an op |
| Party invite refused | Both need `party_info` with the same `party_type`; the target can't already be in a party |
| Art doesn't show | Resource pack enabled, F3+T, folder names match the set id exactly (`my_pack` / `my_set`) |
