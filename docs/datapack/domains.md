# Domains

## 20. Domains

A domain is a temporary challenge: players are sent into rooms you built, clear objectives (fight waves, reach a
spot, survive, copy a drawing, count anything...) and get rewards at the end. Every run gets its own copy of the
rooms in the `fulkor_lib:domain` void dimension (runs are 1024 blocks apart, so they never meet), and the copy is
removed afterwards. Everything below is optional and mixes freely: the same file format makes an arena, an artifact
domain, a parkour course, a puzzle room or a multi-floor tower.

Domain files: `data/<namespace>/fulkor_lib/domain/<name>.json`, id `<namespace>:<name>`. Fulkor Lib ships a default
(`fulkor_lib:artifacts_domain`); a datapack replaces a default with a file of the same id, or turns it off with
`"enabled": false`. Broken files are logged and listed by `/fulkor_lib domain list` with the reason.

**How a run goes**

1. **Entry.** `/fulkor_lib domain start <domain>` (alone, or a party: see "Parties and domains") or the
   `fulkor_lib:enter_domain` action. Every player is checked (`requires`, entry limit, cost); then each pays the cost,
   where they stood is saved, the rooms are placed and everyone goes to the first floor. Survival players switch to
   adventure mode inside.
2. **Floors**, in order. Each floor: a countdown (`start_delay` on the first floor, its `wave_delay` on later ones),
   then its objectives and waves. Events can run between waves, each in its own room.
3. **The end.** Cleared: rewards (see "Rewards"). Failed: time ran out, deaths, everyone out. After `return_delay`
   everyone goes back where they were, in their old game mode, and the rooms are removed.

- **Nobody really dies inside.** The death is cancelled (inventory, XP, no death screen, totems not used up) and
  `on_death` decides what happens.
- **Logging out** takes that player out (sent back on their next join). A crash or restart never strands anyone:
  return points are saved and leftover rooms are removed on the next start.
- **Domain enemies drop nothing** (no loot, gear or XP).
- A boss bar shows the domain, floor, wave, enemies left, the current objective's progress, lives and the time.

### Top-level fields

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | text | the file name | Shown in titles and the boss bar (a string or a text component) |
| `enabled` | boolean | `true` | `false` = can't be started (turn off a default) |
| `rooms` | object, required | | `name: structure id` or `name: { "structure": id, "offset": [x, y, z] }`. Placed side by side (16 blocks apart) unless `offset` says where, from the run's corner |
| `floors` | list, required | | The floors, played in order (below) |
| `entry` | object | free, anyone | Cost, requirements and limits (below) |
| `counters` | object | none | Named counters for objectives and reward tiers (below) |
| `reward` | object | nothing | What clearing it gives (below) |
| `on_death` | `player`, `party`, `lives` | `player` | `player`: that player is out (sent back, no reward), the others go on. `party`: one death fails the whole run. `lives`: shared lives; a death sends that player back to their checkpoint or the stage start, and the run fails when they run out |
| `lives` | number | `3` | Lives for `on_death: lives` |
| `start_delay` | ticks | `100` | Countdown before the first floor |
| `return_delay` | ticks | `100` | Time between the end and being sent back |
| `adventure_mode` | boolean | `true` | Survival players are in adventure mode inside (they can't break or place blocks; see "Items handed out") |
| `enter_sound` | sound event id | `fulkor_lib:domain.enter` | Played to each player as they go in |

### Rooms
Build each room in any world and save it with a structure block (Save mode, up to 48 x 48 x 48). That gives
`<world>/generated/<namespace>/structures/<name>.nbt`; put it in your datapack at
`data/<namespace>/structure/<name>.nbt` and use `<namespace>:<name>` in `rooms`. Every position in a floor or event
is counted from its room's corner (the structure block's origin, `0 0 0`): the numbers the structure block
shows. `.5` = the middle of a block. Yaw: 0 = south, 90 = west, 180 = north, -90 = east.

The domain dimension is an endless void at night (zombies don't burn): close rooms that need it, and light them.
Anyone who falls far below a room is handled by `fall` (or counts as a death without one).

### Floors and events (stages)
A floor and an event are both *stages*: a part of the run in one room. They share these fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | text | none | Title shown when it starts |
| `room` | room name | the first room | Where it happens |
| `spawn` | `[x, y, z]`, required | | Where players appear |
| `yaw` | number | `0` | Which way they face |
| `objectives` | list | none | What has to be done (below) |
| `complete` | `all`, `any` | `all` | All required objectives, or any one of them |
| `time_limit` | ticks | `0` (none) | For a floor: counted from the end of its countdown, paused during events. For an event: its own clock |
| `on_fail` | `party`, `player` | `party` | When time runs out: `party` = the run fails. `player` = every player who hasn't done their own part (per-player objectives, `each` areas) is out; if the stage is then complete, the run goes on |
| `fall` | `{ "below": y, "mode": ... }` | death below y -10 | `below` = y from the room's floor (0); `mode`: `checkpoint` (back to their last checkpoint, else the spawn), `floor_start` (back to the spawn), `fail` (counts as a death: `on_death` decides) |
| `checkpoints` | list of `{ "from", "to", "spawn" }` | none | Boxes; walking into one saves it as that player's checkpoint (`spawn` = where they come back; default the box's bottom middle) |
| `give` | list of items | none | Handed to every player when the stage starts and taken back when it ends (see "Items handed out") |
| `on_death` | `player`, `party`, `lives` | the domain's | This stage's own death rule (uses the domain's `lives` count) |

A floor also has:

| Field | Type | Default | Description |
|---|---|---|---|
| `spawn_points` | list of `[x, y, z]` | none | Where enemies can appear; numbered 0, 1, 2... for `at` |
| `waves` | list | none | The floor's waves, in order |
| `wave_sets` | list | none | Several sets of waves; ONE is picked per run (by `weight`). Use either this or `waves` |
| `wave_delay` | ticks | `60` | Pause between waves (and the countdown of a later floor) |
| `events` | object | none | Events between waves (below) |

**When is a floor cleared?** When its required objectives are done (`all` / `any`). A floor with no required
objectives is cleared when its last wave (and any event after it) is done. Waves don't have to be cleared for a floor
with objectives: they're pressure while players work on the objectives, and they stop when the floor ends. A floor may
have no enemies at all.

### Objectives
Every objective has `"type"` and may have `"optional": true` (not needed to clear; it still counts for
`objectives_done` in reward tiers). `scope` (`party` = everyone's numbers together, `player` = each player must reach
it on their own) defaults to `party`. Kills and counters count from the moment the stage started.

| Type | Fields | Done when |
|---|---|---|
| `kill` | `count`, `entity` (ids or `#tags`, optional), `scope` | That many kills (by players, their projectiles or their memosprites) |
| `counter` | `counter` (an id from `counters`), `target`, `scope` | The counter reaches the target |
| `area` | `from`, `to` (a box), `who` | `any`: one player gets there (counts for everyone). `all`: every player is inside at the same time. `each`: every player has been there |
| `survive` | `time` (ticks) | That much time passes |
| `copy_build` | see below | The drawing is copied |

**copy_build** (an art challenge): a picture is shown and players copy it with blocks they're given.

| Field | Default | Description |
|---|---|---|
| `display` | required | The picture's bottom-left cell (as seen by the players) |
| `canvas` | required | The canvas's bottom-left cell |
| `facing` | `north` | The way the picture and canvas face (toward the players): `north`, `south`, `east`, `west` |
| `canvas_block` | `minecraft:white_concrete` | The wall behind the canvas: the given blocks can only be placed on it (and on each other) |
| `drawings` | required | One is picked at random each time: `{ "name": "Heart", "rows": [...], "palette": { "R": "minecraft:red_wool" } }` |
| `accuracy` | `1` | 1 = exact; `0.9` = 90% of the cells right is enough |

Rows go top to bottom, one character per cell, up to 5 x 5. A palette character = that block; `.` or a space = the
cell must stay empty. Build the room so the canvas cells are in front of a wall of `canvas_block` (the cells
themselves are air) and the display cells are in front of any other wall. The picture is drawn with block display
entities (nothing can be built on it). Each player gets exactly the blocks the drawing needs; they can break them
again (the drops are placeable again) and they're taken back at the end.

### Counters
Counters count things players do, per player, for the whole run. Objectives and reward tiers read them.
```json
"counters": {
  "pyro_damage": { "trigger": "genshin_damage", "element": "pyro" },
  "melts":       { "trigger": "reactions", "reaction": "melt" },
  "gems":        { "trigger": "item_pickup", "item": "minecraft:emerald" }
}
```

| Trigger | Counts | Filters |
|---|---|---|
| `damage_dealt` | Damage dealt (any kind) | `entity` (who was hit) |
| `damage_taken` | Damage taken | `entity` (who hit) |
| `hits` | Hits that landed | `entity` |
| `genshin_damage` | Genshin damage dealt | `element` (incl. `physical`), `category` (`normal_attack`, `charged_attack`, `plunging_attack`, `skill`, `burst`, `none`), `entity` |
| `healing_done` | Healing by `fulkor_lib:genshin_heal` | |
| `shielding_done` | Shield HP given | `element` (the shield's, or `none`) |
| `kills` | Kills | `entity` |
| `deaths` | Deaths inside | |
| `reactions` | Reactions triggered | `reaction` (`melt`, `vaporize`, `overloaded`, `swirl`...), `entity` |
| `item_pickup` | Items picked up | `item` |
| `block_break` | Blocks broken | `block` |
| `block_place` | Blocks placed | `block` |

Filters take one value or a list; entity, item and block filters also take `#tags`. `count`: `amount` (add the
amount: damage, healing, item count) or `events` (+1 each time). Damage, healing, shielding and pickups default to
`amount`, the rest to `events`. A projectile counts for its owner, a memosprite for its memomaster.

### Waves
A wave is a list of `spawns`; the next wave starts `wave_delay` after the last enemy of the current one dies.

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | text | none | Subtitle when it starts |
| `spawns` | list | | `{ "entity", "count" (1-64), "at" (spawn_points numbers; default all, taken in turn), "equipment" (slot -> item), "nbt" (an SNBT string like /summon), "attributes" (modifiers, below), "powers" (Apoli power ids given to each) }` |
| `modifiers` | list | none | For this wave (below) |
| `random_modifiers` | `{ "pick": n, "pool": [...] }` | none | `n` different entries of the pool are picked when the wave starts (an entry is one modifier or a list of modifiers); the picks are shown in the title |

A wave set (`wave_sets`) is `{ "name", "weight" (default 1), "modifiers" (for every wave of the set), "waves" }`.
The picked set's name is shown when the floor starts.

**Modifiers** change attributes for the length of a wave (players) or for good (enemies, given when they spawn):

| Field | Default | Description |
|---|---|---|
| `target` | `players` in a wave, `enemies` in a wave set or `attributes` | Who gets it |
| `attribute` | | A Fulkor stat name (`atk`, `normal_attack_damage_bonus`, `pyro_resistance`...) or any attribute id (`minecraft:max_health`, `minecraft:movement_speed`...) |
| `amount` | `0` | The value (percent stats as fractions: 0.5 = 50%) |
| `operation` | `flat` | `flat`, `percent` (of the base), `multiply_total` |
| `elements` | none | `"party"`: write `{element}` in the attribute (`{element}_resistance`) and it applies once for every element of the party: every element among all team characters of every player inside |
| `damage_taken` | | Instead of an attribute (enemies only): extra damage taken, `1.0` = +100% (a multiplier in the damage formula) |
| `kinds` | `reactions` | For `damage_taken`: `direct`, `amplifying` (Vaporize / Melt hits), `catalyze` (Aggravate / Spread hits), `transformative` (reaction damage), `reactions` (the last three) |

Health given by a modifier is filled up when the enemy spawns.

### Events
```json
"events": { "after_waves": [1, 2], "pool": [ { stage }, { stage } ], "repeat": false }
```
After each wave number in `after_waves` (1 = after the first wave) one event of the `pool` runs, picked at random;
without `repeat`, an event is never picked twice in a run. Players are sent to the event's room; when it's done
("Event cleared!", 3 seconds later) they come back to the floor's spawn and the next wave follows. The floor's clock is paused during an event, and the
floor's objectives keep their progress. An event fails like any stage (`time_limit` + `on_fail`, deaths).

An event can also have its own enemies: give it `spawn_points` and `waves` (or `wave_sets`, one picked by weight) and
`wave_delay`, exactly like a floor (positions from the event's room). Then an event without required objectives is
cleared when its last wave is; with objectives, they decide and its waves are pressure. The floor's own waves wait
and go on afterwards. An event can't have events of its own.

### Entry: cost, requirements, limits
```json
"entry": {
  "cost": [ { "currency": "primogem", "amount": 1 } ],
  "requires": { "genshin_only": true, "on_fail": "block", "message": "Genshin characters only" },
  "limit": { "count": 3, "reset": "minecraft_day" }
}
```

- **`cost`**: a list; every player pays it all. `{ "currency": "primogem" | "wish", "amount" }` from the wallet, or
  `{ "item": id or full stack, "count" }` from the inventory (only an id = any stack of that item; with
  components = exactly that).
- **`requires`**: `genshin_only` (a Genshin character; with a team, the on-field one), `origins` (has one of
  them), `exclude_origins`, `party_size` `{ "min", "max" }`, `condition` (any Apoli entity condition), `message`
  (shown when someone is refused), `on_fail`: `block` (anyone failing = nobody goes in; the message names who and why)
  or `skip` (they stay behind, the others go in).
- **`limit`**, counted per player: `count` entries per period. `reset`: `minecraft_day` (the world's day counter;
  sleeping moves it on), `real_time` with `"time": "04:00"` (daily at that server time), or `cooldown` with
  `"cooldown": ticks` (at most `count` entries within that long). A player out of entries counts as failing
  `requires`. An entry is used up when the player goes in, so a cooldown runs from the entry, not from the end.

Cost, requirements and limits apply to players starting it themselves and to `enter_domain`. An op's
`/fulkor_lib domain start <domain> <player>` skips them.

### Rewards
```json
"reward": {
  "rolls": "per_player",
  "limit": { "count": 1, "reset": "real_time", "time": "04:00" },
  "drops": [ { "type": "item", "item": "fulkor_lib:primogem", "count": 20 } ],
  "tiers": [
    { "name": "Quick",     "requires": [ { "stat": "time_left", "at_least": 60 } ], "drops": [ ... ] },
    { "name": "Flawless",  "requires": [ { "stat": "deaths", "scope": "party", "at_most": 0 } ], "drops": [ ... ] }
  ],
  "tier_mode": "best"
}
```

- **`rolls`**: `per_player` (each player rolls their own) or `shared` (one roll, everyone gets a copy).
- **`limit`**: like the entry limit, per player: a player past it clears the domain but gets nothing (told why);
  the others still get theirs. Entering can stay free while rewards are limited.
- **`drops`**: always given. `tiers`: extra drops for reaching run stats; `tier_mode` `best` (only the last tier
  reached in the list) or `all`.
- Tier `stat`s: `kills`, `deaths`, a counter id (with `scope` `player` = that player's own, `party` = everyone's),
  `time_left` (seconds left on the last floor's clock), `time_taken` (seconds), `floors_cleared`,
  `objectives_done`; `at_least` / `at_most`.

**Drops** (each may have `"chance"`, 0 to 1):

| Type | Fields |
|---|---|
| `item` | `item` (id or full stack), `count` |
| `loot_table` | `loot_table` (rolled for the player) |
| `command` | `command` (one or a list; run as the player at level 2, silently) |
| `experience` | `amount` |
| `artifact` | `sets` (one picked at random per artifact; or `"all"` = every loaded set whose file doesn't say `"random_drops": false`), `exclude_sets` (left out), `piece` (default random), `count`, `id` (a name other drops can follow) |
| `artifact` following another | `same_set_as` (another artifact drop's `id`), `other_piece` (`true` = never the same piece as the one it follows) |
| `pick` | `count`, `from` (drops with a `weight`): that many weighted picks |
| `nothing` | gives nothing (a "nothing" choice in a `pick`) |

Example, "4 random artifacts + 1 more of the same set as one of them, a different piece":
```json
"drops": [
  { "type": "artifact", "id": "main", "sets": ["my_pack:gladiator", "my_pack:thunder"], "count": 4 },
  { "type": "artifact", "same_set_as": "main", "other_piece": true }
]
```
**Where rewards go:** the inventory first; artifacts that don't fit go into the player's Artifacts Bag (see the
artifact menu); anything still left drops at their feet when they're back, with a chat line saying so.

### More options
Every option below is optional and works in any domain.

**Entry extras** (inside `entry`):
```json
"entry": {
  "cost": [ { "currency": "primogem", "amount": 20 } ],
  "pay": "clear",
  "refund_on_fail": false,
  "open": { "days": ["monday", "thursday"], "from": "10:00", "to": "22:00" },
  "requires": {
    "cleared": ["my_pack:first_domain", "my_pack:boss_domain/2"],
    "messages": { "cost": "{player} needs 20 Primogems", "cleared": "{player} must clear the first domain first" }
  },
  "limit": { "count": 1, "reset": "weekly", "day": "monday", "time": "04:00", "per": "party" }
}
```

- `pay`: `enter` (default; taken when going in) or `clear` (checked when going in, taken only when the domain is
  cleared; a player who can't pay any more at that point gets no reward). `refund_on_fail` (with `pay` enter): the
  cost is given back to a player who is out or when the run fails (online players).
- `open`: the domain can only be entered on those `days` (empty = every day) between `from` and `to` (server clock;
  `from` equal to `to` = all day; `22:00` to `02:00` goes past midnight and counts for the day it started).
- `requires.cleared`: domain ids every player must have cleared before; `"id/level"` = that level of it. Clears are
  saved per player in the world.
- `requires.messages`: your own text for a reason, keys `closed`, `genshin_only`, `origins`, `exclude_origins`,
  `condition`, `cleared`, `limit`, `cost`; `{player}`, `{domain}` and `{reason}` (the built-in reason) are filled in.
  The headline is still `message`, and every refused player gets one line after it.
- `limit` (entry and reward): `reset` can also be `weekly` with `day` (`monday` ... `sunday`, default monday) and
  `time`. `per`: `player` (default) or `party` (one shared count for the whole party; one run uses it once).

**Rewards:** `first_clear` is a drops list given only the first time a player clears the domain (or that level),
on top of the normal drops; always rolled per player.

**Enemies** (on a spawn):
```json
{ "entity": "minecraft:ravager", "boss": { "name": "The Beast", "color": "red" }, "drops": true,
  "scaling": [ { "per": "player", "attribute": "health", "amount": 1.0, "stack": "multiply" } ] }
```

- `boss`: `true` or `{ name, color }` (pink, blue, red, green, yellow, purple, white; default red): a boss bar with
  its health for everyone in the run.
- `drops`: `true` = it keeps its normal loot (domain enemies drop nothing otherwise).
- `scaling` (on a spawn, or at the top of the domain for every enemy): `per` `player` (each player past the first
  `after`, default 1), `character` (each team character past the first `after` of every player, added up) or
  `own_character` (only the team of the player the enemy belongs to: a `per_player` / `on_player` spawn's own
  player; others count everyone like `character`);
  `attribute`: `health`, `damage`, `count` (more of that spawn) or any attribute / Fulkor stat; `amount` per step;
  `stack` `add` (0.02 x 3 steps = +6%) or `multiply` (1.0 = x2 per step: x2, x4, x8).
  Examples: "HP doubled for each extra player" = `per player, health, 1.0, multiply`; "+2% HP for every character
  past the first of each player" = `per character, after 1, health, 0.02`.

**Actions** (`"actions": { "start": [...], "clear": [...], "fail": [...] }`) on the domain, any floor / event, or
any wave (waves: start and clear). Each entry is `{ "command": "..." or [...], "as": "players" | "server" }` and / or
`{ "entity_action": { Apoli entity action } }` (run on each player). `as` players = each player runs it at their
position (level 2, silent); `as` server = run once at the current room's corner, so `~ ~ ~` is the room corner
(`setblock ~5 ~1 ~3 air` opens a door).

**Room rules** (`"rules"` on the domain or a floor / event; a stage's own fields win):
`time` (ticks or `day`, `noon`, `sunset`, `night`, `midnight`, `sunrise`) and `weather` (`clear`, `rain`, `thunder`)
are shown only to the run's players (looks only: the domain dimension is shared), `banned_items` (ids or `#tags`) can't
be used, and elytra flight with a banned chest item is stopped. Building is still controlled by `adventure_mode` and
the items a stage `give`s.

**Players:**

- `on_logout`: `out` (default; a logout takes that player out) or `rejoin` (they stay in the run and come back at
  their checkpoint or the stage spawn, with the stage's items; their wave buffs come back with the next wave). If
  everyone is offline for `rejoin_time` ticks (default 1200 = 60 s) the run fails.
- `spectate`: `true` = a player who is out from a death (`on_death` player) stays as a spectator and watches the rest;
  they go back with everyone at the end (or with `/fulkor_lib domain leave`).

**Events in a row** (inside a floor's `events`): `"count": 5` plays that many events one after another when the floor
starts, before its own waves; `"max_repeat": 2` (each event at most that often, default 1) and `"always": ["Horse Race"]`
(event names that must be in every row). `after_waves` still works for events between waves.

**Event countdown:** `"start_delay": 200` on an event (ticks): players are moved to its room, a countdown shows, and
its objectives, waves, items and start actions begin when it ends.
`"freeze_countdown": true` on any stage holds players (and what they ride) in place while its countdown runs:
no walking or jumping until it ends. On a floor that is the domain's `start_delay` (first floor) or the floor's
`wave_delay`; on an event its own `start_delay`.

**Boss mechanics** (any spawn / wave, made for boss fights):

- Spawn `solo_count`: the count used when only ONE player is inside (e.g. `count` 3 per player, `solo_count` 5).
- Spawn `anchored: true`: held on its spawn spot every tick (pushing mobs, knockback, anything); it can still turn
  and attack. Pair it with `movement_speed` -100% so it doesn't keep trying to walk.
- Spawn `on_player: true`: one group per player (like `per_player`), spawned AT that player. `above` (blocks, default
  0) lifts any spawn that much higher: things fall in from the sky. Spawn `area: {from, to}`: random spots inside
  that box of the room instead of the spawn points.
- Wave `scatter: [[x, y, z], ...]`: at the wave's start players are teleported to these points, one each in a random
  order (more players than points: they share), facing the points' middle.
- Wave `timers: [{every, first, scatter, spawns, actions}]`: every `every` ticks while the wave runs (first after
  `first`, default = `every`) its players are scattered, its spawns appear and its actions run (any of the three).
- Spawn `on_hurt: {cooldown, scatter, spawns, actions}`: when that enemy takes damage, the same three things happen;
  then not again for `cooldown` ticks (default 200, at least 10).
- Spawns from timers and on_hurt get the wave's enemy modifiers too. Give them `"counts": false` so the wave (and the
  floor) clears when the boss dies; they're removed when the stage ends.
- Explosions inside domains never break blocks (damage and looks are unchanged).
- A floor may hold only a row of events (`events` with `count`) and no waves: it clears after its last event.

Example: a big stationary zombie that throws everyone to the corners when hit, adds zombies every 15 s and charged
creepers every 30 s (the creepers' explosions don't hurt the boss side: give the boss and its zombies an Apoli
`apoli:invulnerability` power with `damage_condition` `apoli:attacker` + entity type creeper):
```json
{
  "name": "The Rotting Giant",
  "scatter": [ [4.5, 1, 4.5], [28.5, 1, 4.5], [4.5, 1, 28.5], [28.5, 1, 28.5] ],
  "spawns": [
    { "entity": "minecraft:zombie", "at": [0], "boss": { "name": "The Rotting Giant" }, "anchored": true,
      "attributes": [ { "attribute": "minecraft:scale", "amount": 2 },
                      { "attribute": "minecraft:movement_speed", "amount": -1, "operation": "multiply_total" } ],
      "on_hurt": { "cooldown": 200, "scatter": [ [4.5, 1, 4.5], [28.5, 1, 4.5], [4.5, 1, 28.5], [28.5, 1, 28.5] ],
                   "spawns": [ { "entity": "minecraft:zombie", "count": 3, "solo_count": 5, "per_player": true,
                                 "counts": false } ] } }
  ],
  "timers": [
    { "every": 300, "spawns": [ { "entity": "minecraft:zombie", "count": 3, "solo_count": 5, "per_player": true,
                                  "counts": false } ] },
    { "every": 600, "spawns": [
      { "entity": "minecraft:creeper", "on_player": true, "above": 12, "counts": false,
        "nbt": "{powered:1b,ignited:1b,Fuse:100s}" },
      { "entity": "minecraft:creeper", "count": 5, "area": { "from": [3, 1, 3], "to": [29, 1, 29] }, "above": 12,
        "counts": false, "nbt": "{powered:1b,ignited:1b,Fuse:100s}" } ] }
  ]
}
```

**Timeouts that just end it:** `"on_fail": "none"` on a stage: when its time runs out it simply ends as cleared.

**Bound enemies** (on a spawn): `"per_player": true` = `count` of them for EACH player (`"split": true` = `count` is a
total shared out evenly: 20 over 3 players = 7, 7, 6), each one bound to its player: it keeps that player as its
target, and the enemy and its player both get the tag `bound_tag` (default `"domain_bound_{n}"`, `{n}` = the player's
number in the run; the player's tag is taken off when the stage ends). Apoli powers can then check the tags, e.g.
"only my player can hurt me": `apoli:modify_damage_taken` with a bi-entity condition "actor and target both have
`domain_bound_1`" (one pair per number, or `apoli:or` of them).
`"counts": false` = not an enemy (doesn't hold up the wave, not targeted; removed with the stage's enemies), and
`"ride": true` (with `per_player`) puts its player on it: mounts, e.g. a saddled tame horse
(`"nbt": "{Tame:1b,SaddleItem:{id:\"minecraft:saddle\",count:1}}"`). `"on_spawn": [actions]` runs commands as the
spawned entity or Apoli entity actions on it.

**Powers for players:** `"player_powers": ["my_pack:fireball_weakness"]` on a floor / event: given to each player when
it starts, taken away when it ends, when they leave, and on their next join.

**Race objective:** `{ "type": "race", "from": [...], "to": [...], "rewards": [ { "top": 3, "drops": [...] } ] }`:
players (or what they ride) entering the finish box get their place, announced in chat; each `rewards` entry is given
right away to finishers in the first `top` places. Done when everyone finished; pair it with a `time_limit` and
`"on_fail": "none"` so slow players just get nothing.

**Drop type `nothing`:** gives nothing; for a "nothing" choice inside a `pick` (`{ "type": "nothing", "weight": 10 }`).

**Levels** (difficulty levels in one file):
```json
"levels": [
  { "id": "1", "name": "Level I" },
  { "id": "2", "name": "Level II", "enemy_modifiers": [ { "attribute": "minecraft:max_health", "amount": 0.5, "operation": "percent" } ],
    "entry": { "requires": { "cleared": ["my_pack:my_domain/1"] } },
    "reward": { "drops": [ { "type": "item", "item": "fulkor_lib:primogem", "count": 40 } ] } }
]
```

- Starting a domain with levels without naming one shows a clickable level list in chat;
  `/fulkor_lib domain start <domain> level <id>` picks one, `enter_domain` takes `"level"`.
- A level may have its own `entry` and `reward` (replacing the domain's; its limits are counted for that level
  alone), plus `enemy_modifiers` and `scaling` on top of the domain's. Without its own `entry` / `reward` it uses the
  domain's (and its limits).
- Clears count for both `"id"` and `"id/level"`.

### Items handed out
In adventure mode players can't break or place blocks, except with items whose `can_place_on` / `can_break`
components allow it. A stage's `give` list uses that for puzzles: a block that may only be placed on gold blocks:
```json
"give": [ { "id": "minecraft:oak_planks", "count": 3,
            "components": { "minecraft:can_place_on": { "predicates": [ { "blocks": "minecraft:gold_block" } ] } } } ]
```
Everything a domain hands out is taken back when the stage ends, when the player leaves, and on their next join.

### Parties and domains

- **Ops** can always use the domain commands; `/fulkor_lib domain start <domain> <player>` sends a player in alone
  at once (no checks, no cost).
- **Everyone else**: `/fulkor_lib domain start <domain>` works if their `party_info` is a party type that can do
  domains (`genshin`; your own types with `"domains": true`).
  - **Not in a party**: you go in alone (after the entry checks).
  - **In a party**: only the leader can start. Every online member is checked first (`on_fail` block / skip);
    every other member who can go gets [Accept] [Decline] (or `/fulkor_lib domain accept` / `decline`) and has
    **30 seconds**. When all accepted, they're checked again, pay, and go in together. A decline, the time running
    out, or someone leaving the party or going offline cancels it.
- **Leaving** (`/fulkor_lib domain leave`): alone, the run fails. The leader leaving fails it for everyone;
  anyone else leaving only takes themselves out (no reward).
- Allies in a party can't hurt each other unless the party allows it (`ally_pvp`).

### Commands and Apoli

- `/fulkor_lib domain start <domain>` (`level <id>` for a level), `leave`, `accept`, `decline`; ops:
  `start <domain> <player> [level]`,
  `leave <player>`, `list` (every domain file with its errors, and the running domains with floor, wave, wave set and
  event).
- Actions: `{ "type": "fulkor_lib:enter_domain", "domain": "my_pack:my_domain", "level": "2" }` (`level` optional; that player alone, with the entry
  checks and cost; the reason shows on the action bar if they can't), `{ "type": "fulkor_lib:leave_domain" }`.
- Condition `fulkor_lib:in_domain` (`"domain"` optional).
- Events for `fulkor_lib:action_on_event` (no sender: use `entity_action`): `fulkor_lib:domain_start`,
  `fulkor_lib:domain_wave` (a wave spawned), `fulkor_lib:domain_complete` (cleared, after the rewards),
  `fulkor_lib:domain_fail` (the run failed, or that player is out).
- Domain enemies with `powers` hold them with the source `fulkor_lib:domain`.

### Tutorial: a two-floor domain
**1. Build and save the rooms.** An arena (open floor, a few pillars) saved as `my_pack:domain/arena`, and a
parkour line saved as `my_pack:domain/jumps`. Note the positions you need with F3 (look at a block: its position minus
the structure block's origin) or count from the structure block's corner.

**2. Write `data/my_pack/fulkor_lib/domain/trial.json`.**
```json
{
  "name": "Trial of Wind",
  "entry": { "cost": [ { "currency": "primogem", "amount": 5 } ], "limit": { "count": 3, "reset": "minecraft_day" } },
  "on_death": "lives",
  "lives": 3,
  "rooms": { "arena": "my_pack:domain/arena", "jumps": "my_pack:domain/jumps" },
  "counters": { "swirls": { "trigger": "reactions", "reaction": "swirl" } },
  "floors": [
    {
      "name": "The Arena",
      "room": "arena",
      "spawn": [16.5, 1, 26.5], "yaw": 180,
      "time_limit": 3600,
      "spawn_points": [ [8.5, 1, 8.5], [24.5, 1, 8.5] ],
      "waves": [
        { "spawns": [ { "entity": "minecraft:zombie", "count": 6 } ] },
        { "name": "Archers", "spawns": [ { "entity": "minecraft:skeleton", "count": 4 } ],
          "modifiers": [ { "target": "players", "attribute": "anemo_damage_bonus", "amount": 0.3 } ] }
      ],
      "objectives": [ { "type": "counter", "counter": "swirls", "target": 5, "optional": true } ]
    },
    {
      "name": "The Climb",
      "room": "jumps",
      "spawn": [2.5, 1, 2.5],
      "time_limit": 1200,
      "on_fail": "player",
      "fall": { "below": -3, "mode": "checkpoint" },
      "checkpoints": [ { "from": [0, 1, 20], "to": [4, 2, 23] } ],
      "objectives": [ { "type": "area", "from": [0, 3, 40], "to": [4, 4, 44], "who": "each" } ]
    }
  ],
  "reward": {
    "drops": [ { "type": "item", "item": "fulkor_lib:primogem", "count": 20 } ],
    "tiers": [ { "name": "Wind Master", "requires": [ { "stat": "swirls", "at_least": 5 } ],
                 "drops": [ { "type": "item", "item": "fulkor_lib:wish" } ] } ]
  }
}
```
The first floor has optional objectives only, so it clears when both waves are done; the second clears when every
player reached the goal box (anyone not there when its 60 s run out is out, the others go on).

**3. Try it.** `/reload`, then `/fulkor_lib domain list` (it shows any mistake), then
`/fulkor_lib domain start my_pack:trial`.

**Ideas:** an Abyss-like tower = many floors with `wave_sets` and harder modifiers; an ambush = an event with
its own `waves`; a "one fall fails everyone" course = that stage's `on_death: party` + `fall` mode `fail`; a farming domain = `loot_table`
and `pick` drops with a daily reward `limit` (the mod's own `fulkor_lib:farming_domain` = a row of random events,
then a boss floor: open its file for a full example); a "no one may fall" course = `on_death: party` + `fall` mode `fail`; a
puzzle = `give` blocks that only go on certain blocks, plus a `counter` on `block_place`.

---
