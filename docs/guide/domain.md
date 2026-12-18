# Part A: a domain

A domain = one or more rooms (structure files) + a domain file (floors, objectives, waves, entry, rewards).
All domains share one empty dimension, `fulkor_lib:domain`; you never make a dimension yourself. When someone enters,
copies of your rooms are placed there just for that run and removed afterwards.

## A1. Build the rooms

1. Build each room in any world (a creative flat world is easiest). Up to 48 x 48 x 48 blocks per room; a domain
   can have as many rooms as you like (an arena, a parkour course, a puzzle room...).
2. Outside is a void. Close a room if nobody should fall out, or leave it open on purpose (parkour) and use `fall` in
   the domain file to decide what a fall does.
3. **Light it** (sea lanterns, lanterns, glowstone...). The domain is always night. Avoid plain ice and snow next to
   light (they melt); packed ice, blue ice and snow blocks are fine.
4. For waves: leave room for enemies, and think about cover (skeletons shoot). High spots (towers) suit ranged enemies.

## A2. Save each room with a structure block

1. `/give @s minecraft:structure_block`, place it just outside one corner of the room (the lowest corner).
2. Right-click it, set the mode to Save.
3. **Structure Name**: `my_pack:domain/arena` (one name per room).
4. **Relative Position** (offset): from the structure block to the room's corner, usually `1 0 1` or `0 1 0`.
   **Structure Size**: the room's width, height and depth. Click Detect if you placed a Corner-mode structure
   block named the same at the opposite corner. Turn Show Bounding Box on and check the white box wraps the room.
5. Click SAVE.
6. The file is now at `<world folder>/generated/my_pack/structures/domain/arena.nbt`. Copy it to your datapack:
   `data/my_pack/structure/domain/arena.nbt` (note: `structure`, singular, in the datapack).

## A3. Find the positions
Every position in the domain file is counted from its room's corner (the corner the white bounding box starts
at: the structure block's position + its Relative Position). That corner is `0 0 0`.

Easy way: stand where you want a point, press F3, read your "XYZ", and subtract the corner's coordinates.
Example: corner at `100 64 200`, you stand at `108.5 65 208.5` -> position `[8.5, 1, 8.5]`.

- `y` is the block the feet are in: if the floor is the room's bottom layer (y 0), standing on it is `y = 1`.
- `.5` puts it in the middle of the block.
- Boxes (goal areas, checkpoints) are two corners, `from` and `to`, whole blocks, both included.

Write down per room: the player spawn, enemy spawn points (they get numbers 0, 1, 2... in the order you write
them), goal / checkpoint boxes, and for a drawing challenge the picture's and the canvas's bottom-left cells.

## A4. Write the domain file
`data/my_pack/fulkor_lib/domain/ice_trial.json` (the domain's id is then `my_pack:ice_trial`). A small one first:
one arena, three waves, a 3 minute clock, 1 Primogem to enter, artifacts as the reward.
```json
{
  "name": "Ice Trial",
  "entry": { "cost": [ { "currency": "primogem", "amount": 1 } ] },
  "rooms": { "arena": "my_pack:domain/arena" },
  "floors": [
    {
      "room": "arena",
      "spawn": [8.5, 1, 8.5],
      "yaw": 180,
      "time_limit": 3600,
      "spawn_points": [ [2.5, 1, 2.5], [14.5, 1, 2.5], [2.5, 1, 14.5], [14.5, 1, 14.5] ],
      "waves": [
        { "name": "The Frozen Dead", "spawns": [ { "entity": "minecraft:zombie", "count": 8 } ] },
        { "name": "Bone Archers",    "spawns": [ { "entity": "minecraft:skeleton", "count": 8 } ] },
        { "name": "Diamond Guard", "spawns": [
            { "entity": "minecraft:zombie", "count": 4, "at": [0, 3],
              "equipment": { "head": "minecraft:diamond_helmet", "chest": "minecraft:diamond_chestplate" } },
            { "entity": "minecraft:skeleton", "count": 4, "at": [1, 2] } ] }
      ]
    }
  ],
  "reward": {
    "drops": [
      { "type": "artifact", "sets": ["my_pack:my_set"], "count": 2 },
      { "type": "item", "item": "fulkor_lib:primogem", "count": 10 },
      { "type": "experience", "amount": 50 }
    ]
  }
}
```

- Times are in ticks (20 = 1 s): `time_limit` 3600 = 3 min, counted after the 5 s countdown (`start_delay`).
- `yaw`: which way players face (0 south, 90 west, 180 north, -90 east).
- `at`: which spawn points that group uses (numbers from `spawn_points`); left out = all of them, in turn.
- `equipment` slots: `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`. Domain enemies never drop anything.
- Any entity works, modded ones too. `"nbt": "{...}"` gives entity data like `/summon`.
- This floor has no objectives, so it's cleared when the last wave is.

## A5. Try it

1. `/reload`, then `/fulkor_lib domain list`: your domain should be listed. If it shows in red, the message says what's wrong.
2. `/fulkor_lib domain start my_pack:ice_trial` sends you in. `/fulkor_lib domain leave` gets you out (counts as failing).
3. Adjust positions / waves, `/reload`, start again. (A changed .nbt also only needs `/reload`.)

## A6. Make it more: one step at a time
Each of these is a small addition to the file above (every field is in reference section 20).

**A random wave set per run.** Replace `"waves"` with `"wave_sets"`: one set is picked by `weight` when the floor
starts, and a set's `modifiers` apply to all of its enemies:
```json
"wave_sets": [
  { "name": "Swarm", "modifiers": [ { "attribute": "minecraft:movement_speed", "amount": 0.3, "operation": "percent" } ],
    "waves": [ ... ] },
  { "name": "Fortress", "weight": 2,
    "modifiers": [ { "attribute": "{element}_resistance", "elements": "party", "amount": 0.5 } ],
    "waves": [ ... ] }
]
```
(`"elements": "party"` = once for every element of the players' team characters: enemies resist the party.)

**Buffs or debuffs for one wave.** In a wave: `"modifiers": [ { "target": "players", "attribute":
"burst_damage_bonus", "amount": 0.5 } ]`, or one picked at random: `"random_modifiers": { "pick": 1, "pool": [ ...
] }`. Enemies taking +100% reaction damage: `{ "target": "enemies", "damage_taken": 1.0, "kinds": ["reactions"] }`.

**An event between waves.** Build a second room (say a parkour line), add it to `rooms`, and on the floor:
```json
"events": {
  "after_waves": [1, 2],
  "pool": [
    { "name": "Parkour", "room": "jumps", "spawn": [2.5, 1, 2.5], "time_limit": 1200, "on_fail": "player",
      "fall": { "below": -3, "mode": "checkpoint" },
      "checkpoints": [ { "from": [0, 1, 20], "to": [4, 2, 23] } ],
      "objectives": [ { "type": "area", "from": [0, 3, 40], "to": [4, 4, 44], "who": "each" } ] }
  ]
}
```
After wave 1 and wave 2 an event from the pool runs (never the same one twice). `who: "each"` = every player must
reach the goal; `on_fail: "player"` = whoever hasn't when the time runs out is out, the others go on. `"who": "all"`
instead = everyone must stand in the goal at the same moment.

**A drawing challenge.** A room with a wall of white concrete (the canvas) and, next to it, any wall for the
picture; the cells in front of both walls stay air:
```json
"objectives": [ { "type": "copy_build", "display": [1, 1, 2], "canvas": [8, 1, 2], "facing": "south",
  "drawings": [ { "name": "Heart", "rows": [".R.R.", "RRRRR", "RRRRR", ".RRR.", "..R.."],
                  "palette": { "R": "minecraft:red_wool" } } ] } ]
```
`facing` = the way the walls face (toward the players). Players get exactly the wool the drawing needs.

**More floors.** Add more entries to `floors`: they're played in order, each in its room, with its own objectives:
`{ "type": "kill", "count": 30 }`, `{ "type": "survive", "time": 1200 }`, `{ "type": "area", ... }`,
`{ "type": "counter", "counter": "gems", "target": 10 }` (with `"counters": { "gems": { "trigger": "item_pickup",
"item": "minecraft:emerald" } }` at the top).

**Who may enter, and how often.**
```json
"entry": {
  "cost": [ { "currency": "primogem", "amount": 1 } ],
  "requires": { "genshin_only": true, "on_fail": "block", "message": "Genshin characters only" },
  "limit": { "count": 3, "reset": "minecraft_day" }
}
```
`on_fail: "skip"` instead lets the others go in without the player who fails. Limits are counted per player.

**Better rewards for doing well.**
```json
"reward": {
  "drops": [ ... ],
  "tiers": [ { "name": "Flawless", "requires": [ { "stat": "deaths", "scope": "party", "at_most": 0 } ],
               "drops": [ { "type": "item", "item": "fulkor_lib:wish" } ] } ],
  "limit": { "count": 1, "reset": "real_time", "time": "04:00" }
}
```
And "4 artifacts + 1 more of the same set as one of them, a different piece":
`{ "type": "artifact", "id": "main", "sets": [...], "count": 4 }` + `{ "type": "artifact", "same_set_as": "main",
"other_piece": true }`.
Instead of listing sets by hand, `"sets": "all"` takes every loaded set (a set file can opt out with
`"random_drops": false`), and `"exclude_sets": ["my_pack:old_set"]` leaves some out.

**How deaths count.** `"on_death": "player"` (default: that player is out), `"party"` (one death fails everyone),
`"lives"` with `"lives": 3` (shared lives, back to the checkpoint each time).
A single floor or event can use its own rule: put `"on_death"` on that stage (e.g. a parkour event where one fall
fails the whole party: `"on_death": "party"` plus `"fall": { "below": -3, "mode": "fail" }`).

**An event with its own enemies.** An event can have waves like a floor (positions from the event's room):
```json
{ "name": "Ambush", "room": "cave", "spawn": [4.5, 1, 4.5], "time_limit": 1200,
  "spawn_points": [ [2.5, 1, 9.5], [7.5, 1, 9.5] ],
  "waves": [ { "spawns": [ { "entity": "minecraft:spider", "count": 4 } ] },
             { "spawns": [ { "entity": "minecraft:cave_spider", "count": 6 } ] } ] }
```
With no objectives it's cleared when its last wave is; add objectives (e.g. `survive`) and they decide instead, with
the waves as pressure. The floor's own waves pause meanwhile and carry on after it.

**A boss that grows with the party.** On a spawn: `"boss": { "name": "The Beast" }` gives it a boss bar, and
`"scaling": [ { "per": "player", "attribute": "health", "amount": 1.0, "stack": "multiply" } ]` doubles its health for
every player past the first. `"per": "character"` counts team characters instead (each player's past the first),
and `"attribute": "count"` spawns more of it.

**Do things at the right moment.** `"actions": { "start": [...], "clear": [...], "fail": [...] }` on the domain, a
floor, an event or a wave: `{ "command": "title @s title \"Go!\"" }` runs for each player,
`{ "command": "setblock ~5 ~1 ~3 air", "as": "server" }` runs once at the room's corner (open a door when a floor
is cleared), `{ "entity_action": { ... } }` runs an Apoli action on each player.

**Set the mood.** `"rules": { "time": "night", "weather": "thunder", "banned_items": ["minecraft:ender_pearl",
"minecraft:elytra"] }` on the domain or one floor.

**A weekly boss with a first-clear bonus.** `"entry": { "pay": "clear", "cost": [ { "currency": "primogem",
"amount": 40 } ], "limit": { "count": 1, "reset": "weekly", "day": "monday" } }` and in the reward
`"first_clear": [ { "type": "item", "item": "fulkor_lib:primogem", "count": 100 } ]`. Paying on clear means a failed
try costs nothing.

**Unlock it step by step.** `"requires": { "cleared": ["my_pack:first_domain"] }` (with a custom line:
`"messages": { "cleared": "{player} must clear the first domain first" }`), or put difficulty `levels` in one file,
each unlocking the next with `"cleared": ["my_pack:this_domain/1"]`. Players starting it get a clickable level list.

**Friendlier runs.** `"on_logout": "rejoin"` lets someone who disconnects come back into the run; `"spectate": true`
lets a defeated player watch the rest. Every field is in the reference ("More options").

**A run of random events, then a boss** (how the built-in Farming Domain works, `data/fulkor_lib/fulkor_lib/domain/
farming_domain.json`): one floor with `"events": { "count": 5, "max_repeat": 2, "always": ["Horse Race"], "pool": [...] }`
and a single boss wave. The five events play first in random order, then the boss.

**One enemy per player that only its player can beat.** A spawn with `"per_player": true` and `"powers":
["my_pack:bound_enemy"]`: each player gets their own enemy, it only chases them, and both carry the tag
`domain_bound_<number>`. The power (see `fulkor_lib:domain/bound_ghast`) cancels damage unless the attacker has the
same tag. Players can get stage-only powers too: `"player_powers"`.

**A horse race.** An event with a mount spawn (`"per_player": true, "counts": false, "ride": true` on a saddled tame
horse), a `race` objective whose `rewards` give the top 3 something, `"start_delay": 200` for a 10 s countdown
(`"freeze_countdown": true` keeps everyone on the start line until it ends), and
`"on_fail": "none"` so the time limit just ends it.

**A boss fight.** A last floor in its own room with one wave: the boss (`boss` bar, `"at": [0]`, a big `scale`,
`movement_speed` -100% + `"anchored": true` to keep it in place, lots of `max_health` / `armor`, RES stats, `damage_taken` for reactions),
`scatter` to send players to the corners when it starts, `on_hurt` on the boss (scatter again + more enemies, with a
`cooldown`), and `timers` for enemies every few seconds. Helpers get `"counts": false` so killing the boss clears it,
`solo_count` for a lone player and `per own_character` scaling. Falling creepers: `on_player` / `area` + `above`, with
`"nbt": "{powered:1b,ignited:1b,Fuse:100s}"`. The Farming Domain's boss floor uses all of it: copy it from the mod's
`farming_domain.json`.

## A7. Let players enter (without commands)
From any Apoli power, with the action `fulkor_lib:enter_domain` (that player alone, with the entry checks and cost).
For example a power that sends the player in when they use a key:
```json
{
  "type": "apoli:active_self",
  "key": { "key": "key.apoli.secondary_active" },
  "cooldown": 20,
  "entity_action": { "type": "fulkor_lib:enter_domain", "domain": "my_pack:ice_trial" }
}
```
Parties go in together with `/fulkor_lib domain start my_pack:ice_trial` by their leader (the others accept). Inside a
domain you can check `fulkor_lib:in_domain` and react to the events `fulkor_lib:domain_start`, `domain_wave`,
`domain_complete`, `domain_fail` with `fulkor_lib:action_on_event` (reference section 20).

**Rules built in:** nobody really dies inside (they keep everything and `on_death` decides); logging out or a crash
never strands anyone; rewards go to the inventory, then (artifacts) the Artifacts Bag, then the player's feet.

---

## A8. Change the rooms of the built-in domains
The mod's own domains (`fulkor_lib:artifacts_domain`, `fulkor_lib:farming_domain`) are plain data files, so a datapack
can swap their rooms the same way it swaps any vanilla file: put a file at the SAME path in your pack.

1. Build and save the new room (A1 + A2).
2. **Same name, same size, same spots:** save it as the room it replaces, e.g.
   `data/fulkor_lib/structure/domain/artifacts/arena.nbt`. Every domain using that room gets yours; nothing else to do.
   Keep the player spawn, enemy spawn points and goal boxes at the same positions (A3), or fix them in step 3.
3. **Anything else (new room, new positions):** copy the domain file into your pack at the same path,
   `data/fulkor_lib/fulkor_lib/domain/farming_domain.json`, and edit it:
   - `rooms`: add your room (`"race": "my_pack:domain/race_track"`) or point an existing name at your structure;
   - in the floor or event that should use it: `room`, `spawn`, `yaw`, `spawn_points`, and the boxes of its
     objectives (`area`, `race` `from` / `to`, `checkpoints`, `fall`) counted from the new room's corner.
4. `/reload`, then try it with `/fulkor_lib domain start <domain> <your name>` (ops: no cost, no checks).

Which room each part uses:

| Domain | Part | Room |
|---|---|---|
| Artifacts Domain | the waves | `arena` |
| Artifacts Domain | Parkour / Sprint / Art Challenge events | `parkour` / `sprint` / `art` |
| Farming Domain | Ghast Shoot | `arena` |
| Farming Domain | the boss (last floor) | `boss` (`fulkor_lib:domain/farming/boss`) |
| Farming Domain | Parkour / Sprint / Art Challenge | `parkour` / `sprint` / `art` |
| Farming Domain | Horse Race | `sprint` (give it its own room: step 3) |

Both domains use the same four structures (`fulkor_lib:domain/artifacts/arena`, `parkour`, `sprint`, `art`), so
replacing one file (step 2) changes it in both. To change only one domain, add a new room name in that domain's file.
