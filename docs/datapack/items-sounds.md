# Items and sounds

## 23. Items and sounds

### Primogem, Wish and the wallet
`fulkor_lib:primogem` and `fulkor_lib:wish` (Ingredients tab) are currencies. A Wish is crafted from 4
Primogems (shapeless). For now the Primogem looks like a Nether Star and the Wish like an orange one.

Each player has a wallet with both, up to 99,999 each, saved with the world (never lost on death):

- **Right-click** a Primogem / Wish stack to put the whole stack in (as much as fits). Only Genshin characters (with a
  team: the one on field) have a wallet.
  The stack is used up, in creative mode too.
- The artifact menu shows both counters left of the Enhance row. Click an icon to take some out: type how many
  (above 128 gives 128). They go to your inventory, or drop at your feet if it's full.
- Give them as domain rewards like any item:
```json
"items": [ { "item": "fulkor_lib:primogem", "count": 3, "chance": 0.5 } ]
```

**Condition `fulkor_lib:currency`** (entity, players, server side): how much of a currency they have.
```json
{ "type": "fulkor_lib:currency", "currency": "primogem", "comparison": ">=", "compare_to": 160 }
```

| Field | Type | Default | Description |
|---|---|---|---|
| `currency` | `primogem` or `wish`, required | | Which counter |
| `comparison` | string | `>=` | `<`, `<=`, `>`, `>=`, `==`, `!=` |
| `compare_to` | 0-99999, required | | The number |

**Action `fulkor_lib:modify_currency`** (entity, players): changes a counter, clamped to 0-99,999.
```json
{ "type": "fulkor_lib:modify_currency", "currency": "primogem", "amount": -160 }
```

| Field | Type | Default | Description |
|---|---|---|---|
| `currency` | `primogem` or `wish`, required | | Which counter |
| `amount` | number or expression, required | | How much (negative takes away) |
| `operation` | `add` or `set` | `add` | `set` = make it exactly `amount` |

Pair them for a price: pay 160 Primogems for a diamond, or get told you can't afford it:
```json
{
  "type": "apoli:if_else",
  "condition": { "type": "fulkor_lib:currency", "currency": "primogem", "compare_to": 160 },
  "if_action": { "type": "apoli:and", "actions": [
    { "type": "fulkor_lib:modify_currency", "currency": "primogem", "amount": -160 },
    { "type": "apoli:give", "stack": { "id": "minecraft:diamond", "count": 1 } }
  ] },
  "else_action": { "type": "apoli:execute_command", "command": "title @s actionbar \"Not enough Primogems\"" }
}
```
Both work for any player; the Genshin-only rule is only for right-clicking the items.

**Command** (op): `/fulkor_lib wallet get <player>`, `wallet set <player> <primogem|wish> <amount>`,
`wallet add <player> <primogem|wish> <amount>` (negative to take).

### Constellations and the Stella Fortuna
Every character has a constellation from C0 to C6. It is stored per entity and per character (the
`character` of its `fulkor_lib:genshin_info`), with the world: switching to another origin keeps it, and going back to
that character brings it back. Deaths, logouts and restarts keep it too. Nothing happens by itself at each level: your
powers check it and decide what C1 to C6 do.

**Stella Fortuna** (`fulkor_lib:stella_fortuna`): right-click to raise your character's constellation by 1. Each one is
bound to one character (component `fulkor_lib:stella_fortuna`: `character`, `negative`) and only works for a player
whose genshin_info `character` is that one. At C6 it is refused and kept, with a message. For now it looks like a water
bottle.

**Negative Stella Fortuna**: crafting a Stella Fortuna with a wither skeleton skull (shapeless) makes a negative one
for the same character. Right-click lowers the constellation by 1; at C0 it is refused and kept. It glints and its
liquid is purple.

**Its look in a resource pack:** normal and negative Stellas are the same item (`fulkor_lib:stella_fortuna`, the
`negative` flag is data), so a model tells them apart with the item property `fulkor_lib:negative` (1 = negative,
0 = normal) in its `overrides`, like vanilla's `pulling` on bows:
```json
{ "parent": "minecraft:item/generated",
  "textures": { "layer0": "my_pack:item/stella" },
  "overrides": [ { "predicate": { "fulkor_lib:negative": 1 }, "model": "my_pack:item/stella_negative" } ] }
```
(at `assets/fulkor_lib/models/item/stella_fortuna.json`). Layer 0 is tinted by the mod (blue / purple): draw it light
grey to keep that, or put your picture on `layer1` to leave it untouched.

Give them out as domain rewards, quest rewards or with the command. In a domain reward, use the full stack form so it
carries the component:
```json
"items": [ { "item": { "id": "fulkor_lib:stella_fortuna", "components": { "fulkor_lib:stella_fortuna": { "character": "raiden_shogun" } } }, "count": 1, "chance": 0.1 } ]
```
Add `"negative": true` next to `character` for a negative one. With `/give`:
`/give @s fulkor_lib:stella_fortuna[fulkor_lib:stella_fortuna={character:"raiden_shogun"}]`.
`character` is written like genshin_info's: `raiden_shogun` means `fulkor_lib:raiden_shogun`; `my_pack:raiden` is used
as is. Tooltips show the character's name from the lang key `fulkor_lib.character.<ns>.<path>`, or else the id's name
("Raiden Shogun").

**Condition `fulkor_lib:constellation`** (entity): compares the current character's constellation. No character = 0.
Server side only.
```json
{ "type": "fulkor_lib:constellation", "comparison": ">=", "compare_to": 2 }
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `comparison` | string | no | `>=` | `<`, `<=`, `>`, `>=`, `==`, `!=` |
| `compare_to` | integer 0 to 6 | yes | | |

**Action `fulkor_lib:modify_constellation`** (entity): changes the current character's constellation. The result
always stays within 0 to 6. Nothing happens without a character.
```json
{ "type": "fulkor_lib:modify_constellation", "amount": 1, "operation": "add" }
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `amount` | integer | yes | | Added (may be negative), or the new value. |
| `operation` | string | no | `add` | `add` or `set`. |

**Expressions:** `genshin_constellation` is the current character's constellation (0 without one), for example
`"amount": "4 + 2 * genshin_constellation"`.

**Commands** (op): `/fulkor_lib constellation get <target>`, `set <targets> <0-6>` (the current character), and
`give <players> <character> [negative] [count]` (Stella Fortunas).

Example: a C1 bonus that only exists from constellation 1:
```json
{
  "type": "fulkor_lib:elemental_infusion",
  "element": "electro",
  "condition": { "type": "fulkor_lib:constellation", "compare_to": 1 }
}
```

### Weapons
Genshin weapons are data: one file per weapon, `data/<namespace>/fulkor_lib/weapon/<name>.json`, id
`<namespace>:<name>`.
```json
{
  "name": "Engulfing Lightning",
  "type": "polearm",
  "damage": 7,
  "attack_speed": 1.2,
  "rarity": 5,
  "description": ["Raiden's polearm."],
  "stats": [ { "stat": "atk", "amount": 10, "operation": "base" }, { "stat": "energy_recharge", "amount": 0.6 } ],
  "powers": [ "my_pack:engulfing_lightning/burst_er" ]
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | yes | | The item's name, in the rarity's color. |
| `type` | string | yes | | `sword`, `claymore`, `polearm`, `catalyst` or `bow`. |
| `damage` | number | yes | | Base DMG. Sword / claymore / polearm: the attack damage, as the tooltip shows it (like a vanilla sword's 6). Catalyst / bow: the base of their hits (see below). |
| `attack_speed` | number, 0.05-20 | no | `1.0` | Attacks per second, as vanilla's tooltip shows it (a vanilla sword is 1.6, an axe 0.8-1.0). Catalyst: its cooldown is 1 / this seconds (1.0 = 1 s, 2.0 = 0.5 s). Bow: not used. |
| `rarity` | 1-5 | no | `4` | How many stars the tooltip shows (always gold). Name color: 1 gray, 2 green, 3 blue, 4 purple, 5 gold. |
| `description` | list of strings or text components | no | none | Extra tooltip lines. A plain string is gray. A text component (the same format as vanilla `lore`: `{ "text": "...", "color": "#B57EDC", "italic": true }`, or a list of them for one line with several colors) keeps its own colors and styles; parts without a color are gray. |
| `stats` | list of `{ "stat", "amount", "operation", "color", "field" }` | no | none | Stats the wielder has while holding it in the main hand. Same names and operations as `fulkor_lib:modify_attribute`; use `"operation": "base"` for Base ATK. Shown in the tooltip; `color` (optional) is that line's color; `field` (optional, default `dual_field`) is for [Teams](teams.md#26-teams-experimental). |
| `stat_color` | color | no | `aqua` | Color of every stat line that has no `color` of its own. A color name (`gold`, `white`, `light_purple`...) or `"#RRGGBB"`. |
| `powers` | list of power ids | no | none | Apoli powers the wielder has while holding it in the main hand (the weapon's passive). |
| `refinements` | object, keys `"2"` to `"5"` | no | none | What changes at each refinement rank: `description`, `stats` and / or `powers` (see [Refinements](#refinements)). |

**Weapon stats and passives**

- `stats` and `powers` count only while the weapon is in the main hand and the holder may use its type (a
  character with another weapon type gets nothing). Switching away removes them on the next tick; `/reload` re-applies
  changed files.
- Base ATK (`"operation": "base"`) is added to the holder's ATK base, so ATK% bonuses multiply it. Like every ATK it
  does not change plain melee hits (those use `damage`); it matters for anything with `"scaling": { "atk": ... }`
  (`genshin_damage`, `genshin_heal`, `genshin_shield`).
- Powers are granted with the source `fulkor_lib:weapon`, so the item needs no condition in them.
- A passive stat that follows another stat live (ATK from Energy Recharge...) is easiest as `apoli:attribute` on a
  Fulkor stat: its `value` can be an expression, re-checked every tick, and it is gone the moment the power is
  removed. `"operation": "multiply_base_additive"` is the same as `percent`:
  ```json
  { "type": "apoli:attribute", "hidden": true,
    "modifier": { "attribute": "fulkor_lib:atk", "operation": "multiply_base_additive",
                  "value": "min(0.5, 0.25 * attribute[fulkor_lib:energy_recharge])" } }
  ```
  Timed buffs after an event (+40% ER for 10 s after the Burst) still need an action with a duration (`modify_attribute`).

**Tooltip colors.** Every line can be colored; a weapon without colors looks like before (stats aqua, description gray):
```json
{
  "name": "Engulfing Lightning", "type": "polearm", "damage": 6, "attack_speed": 1.8, "rarity": 5,
  "stat_color": "#7FD8FF",
  "stats": [
    { "stat": "atk", "amount": 10, "operation": "base", "color": "white" },
    { "stat": "energy_recharge", "amount": 0.6 }
  ],
  "description": [
    [ { "text": "Upon using an " }, { "text": "Elemental Burst", "color": "#B57EDC" },
      { "text": ": +40% Energy Recharge for 10 s." } ],
    { "text": "ATK +25% of your Energy Recharge (at most +50% ATK).", "color": "#E8C46A", "italic": true }
  ]
}
```
Base ATK is white, Energy Recharge light blue (`stat_color`), the first description line gray with "Elemental Burst" in
purple, the second gold and italic. The name's color always follows `rarity`.

**Example: Engulfing Lightning** (Base ATK 10, +60% Energy Recharge; after the Burst +40% Energy Recharge for 10 s;
ATK +25% of Energy Recharge, at most +50%). The weapon file:
```json
{
  "name": "Engulfing Lightning", "type": "polearm", "damage": 6, "attack_speed": 1.8, "rarity": 5,
  "stats": [ { "stat": "atk", "amount": 10, "operation": "base" }, { "stat": "energy_recharge", "amount": 0.6 } ],
  "powers": [ "my_pack:engulfing_lightning/burst_er", "my_pack:engulfing_lightning/atk_from_er" ]
}
```
`data/my_pack/powers/engulfing_lightning/burst_er.json`:
```json
{
  "type": "fulkor_lib:action_on_ability", "hidden": true, "ability": "burst",
  "entity_action": { "type": "fulkor_lib:modify_attribute", "attribute": "energy_recharge", "amount": 0.4, "duration": 200,
                     "id": "my_pack:engulfing_lightning_burst_er" }
}
```
`data/my_pack/powers/engulfing_lightning/atk_from_er.json` (re-read twice a second, so it follows Energy Recharge):
```json
{
  "type": "apoli:action_over_time", "hidden": true, "interval": 10,
  "entity_action": { "type": "fulkor_lib:modify_attribute", "attribute": "atk", "operation": "percent",
                     "amount": "min(0.5, 0.25 * attribute[fulkor_lib:energy_recharge])",
                     "duration": 20, "id": "my_pack:engulfing_lightning_atk" }
}
```
The fixed `id` makes each refresh replace the last one instead of stacking; the 20-tick duration makes it end a second
after the weapon leaves the hand.

**Commands** (op): `/fulkor_lib weapon give <players> <weapon> [refinement]` (tab-completes every loaded weapon) and
`/fulkor_lib weapon list` (id, name, type, rarity, damage, speed).

**How a weapon item works**

- There are five items, `fulkor_lib:sword`, `claymore`, `polearm`, `catalyst`, `bow`. The weapon a stack is lives in
  its component `fulkor_lib:weapon` (the weapon's id). `/give` works too:
  `/give @s fulkor_lib:polearm[fulkor_lib:weapon="my_pack:engulfing_lightning"]` (the name and stats appear within a
  second).
- The name, the tooltip (stars, type, Base DMG / Cooldown for catalysts and bows, description) and the attack stats
  are written onto the stack from the file. Edit the file and `/reload`: weapons players already have update within a
  second.
- A stack whose weapon file is gone (or has another type than the item) keeps its last name and stats; a catalyst or
  bow without a file hits for 1.
- In creative they're not in a creative tab: use the commands.

**Rules for every weapon**

- **Durability:** 1000; bows 1400.
- **No enchanting** at all (enchanting table, books). Anvils only refine them (two copies of the same weapon, see
  [Refinements](#refinements)): no repair, no other merging, no books, no renaming.
- **Right-click does nothing**, except bows (draw). Give characters their own right-click abilities with powers: for
  example `apoli:active_self` with `"key": "key.use"` and the condition `fulkor_lib:matching_weapon`.
- **Weapon types:** a character with a genshin_info `weapon` can't use or hit with the other four types (see
  [Weapon types](#weapon-types)).

**Per type**

| Type | Left click | Right click | Reach | Durability cost |
|---|---|---|---|---|
| Sword | A vanilla sword hit (sweeps) | nothing | normal | 1 per hit, 2 per block mined |
| Claymore | A sword hit with a sweep twice as wide; blunt: hitting a Frozen target Shatters it (like axes and maces) | nothing | +0.5 | 1 per hit, 2 per block |
| Polearm | A sword hit without sweep (only the target) | nothing | +1 | 1 per hit, 2 per block |
| Catalyst | No hit at all: throws the cone (below) | nothing | (cone: 5 blocks) | 1 per cone |
| Bow | A punch (fist damage) | draw (below) | | 1 per normal shot, 2 per charged shot |

Sword, claymore and polearm can't break blocks in creative (like vanilla swords) and mine cobwebs fast. Every
player melee hit, with any weapon, is a Genshin normal attack (normal-attack DMG bonuses apply).

**Catalyst**

- Left click never hits, knocks back or mines anything (not even blocks). Instead, if the catalyst isn't cooling
  down, it throws a cone of dust in the wielder's element: 5 blocks long, 90° wide (45° each side of where
  you look), with a spell sound.
- Everything alive in the cone that you can see (not through walls) takes a Genshin normal attack of the
  weapon's `damage`, gauge 1, with the wielder's element. Dendro Cores in the cone react too (Electro =
  Hyperbloom, Pyro = Burgeon).
- Then the catalyst cools down for 1 / `attack_speed` seconds (the cooldown shows on the item, like ender
  pearls). The cooldown is shared by all catalysts: switching catalysts doesn't skip it.
- Holding the button doesn't repeat: one click, one cone.
- A Frozen player can't cast; a spectator neither.

**Bow**

- No arrows needed (it never uses any). Hold right click to draw; it's fully drawn after 1 s. Then the tip
  shows dust in your element (everyone sees it) and a chime plays once.
- **Released before 1 s** (a very short tap does nothing): a normal shot. A physical arrow, Genshin normal
  attack, 50% of `damage`, no element. It flies faster the longer you drew and spreads a little like a vanilla
  arrow. 1 durability.
- **Released fully drawn:** a charged shot. A glowing arrow in your element, Genshin charged attack, 100%
  of `damage`, gauge 2, perfectly straight. Where it lands (an entity or a block) a 2-block blast goes
  off: 50% of `damage`, gauge 1, charged attack, to everything within 2 blocks except you and the entity the
  arrow hit. 2 durability.
- Arrows can't be picked up and vanish when they hit something (or after 10 s in the air).
- Without a genshin_info element, charged shots and their blast are physical.

**The 3-second element rule (catalysts and bows)**

- A target can get a catalyst's element at most once every 3 s, and a bow's at most once every 3 s (a
  separate timer). Counted per attacker: your hits don't block a teammate's.
- Hits inside those 3 s still deal their full elemental damage (elemental DMG bonus, the target's RES); they just
  don't apply the element (no aura, no reaction).
- For a bow, the charged arrow and its blast share the timer.

**Damage**

- Catalyst and bow hits are normal Genshin hits from the wielder: the DMG bonuses of their category (normal / charged
  attack), the general and elemental DMG bonus, the target's RES and DEF. They don't scale with ATK etc. on their
  own: only `damage` (scale them with powers if you want).
- Melee weapons deal vanilla damage (their attack damage, crits, Sharpness...) plus the normal-attack bonuses.
- Ally PvP rules apply (party members don't hit each other with ally PvP off).

**Events** (for `fulkor_lib:action_on_event`; the holder is always the wielder)

| Event | When | Sender (`sender_action`, the actor of `bientity_action`) |
|---|---|---|
| `fulkor_lib:catalyst_attack` | each cone | the wielder |
| `fulkor_lib:bow_normal_attack` | a normal shot is fired | the wielder |
| `fulkor_lib:bow_charged_attack` | a charged shot is fired | the wielder |
| `fulkor_lib:bow_charged_hit` | a charged arrow hits an entity | the entity it hit |
| `fulkor_lib:bow_charged_impact` | a charged arrow lands anywhere (entity or block) | an impact marker at that spot |

The impact marker is an invisible entity `fulkor_lib:impact_marker` (a vanilla marker: no hitbox, no ticking,
nothing drawn, never sent to players; tag `fulkor_lib_impact`), placed where the arrow landed and removed after
**10 s**. Every charged arrow makes its own, so several can exist at once (a player can make about one per second);
each goes away on its own. Its job: effects that happen at the landing spot later. `sender_action` runs as
the marker, so commands in it run there; with `apoli:delay` (up to just under 10 s) they run there later. Example: a
second burst 2 s after landing:
```json
{
  "type": "fulkor_lib:action_on_event",
  "event": "fulkor_lib:bow_charged_impact",
  "sender_action": {
    "type": "apoli:delay",
    "ticks": 40,
    "action": { "type": "apoli:execute_command", "command": "particle minecraft:explosion_emitter ~ ~ ~" }
  }
}
```
(Put any action there instead: damage around it with commands, play an effect, spawn something.) Markers are never
saved (not on a server stop, not when their chunk unloads): they can't pile up in the world.

The marker is the actor of `bientity_action` here. To leave a field at the landing spot (damage over time, a
delayed explosion that counts as your hit), use `cast_field` with `"owner": "target", "on": "self"`: you own it, it
sits at the marker's spot, and it lasts its full duration even after the marker is gone (section 27, "Field
examples").

**Sounds for now:** catalyst cone = evoker spell, full draw = amethyst chime, charged blast = amethyst break, shots =
vanilla bow. (Own sounds later.)

**Looks** (resource pack): `assets/<namespace>/models/item/weapon/<name>.json` for weapon `<namespace>:<name>`; a bow
also uses `<name>_pulling_0`, `_pulling_1`, `_pulling_2` while drawn (from the start / 65% / 90% of a full draw;
missing ones = its normal model). Any Blockbench "Java Block/Item" model works: textures referenced as
`<namespace>:item/weapon/...`, and set its display (hand, GUI...) positions in Blockbench. A weapon without a model
shows its type's placeholder: iron sword, netherite sword, trident, enchanted book, bow (with the vanilla draw).

### Weapon types
A character whose genshin_info has a `weapon` can't use weapons of the other four types:

- **No using it:** right-click does nothing (a bow can't be drawn; nothing happens on blocks either).
- **No hitting with it:** the arm still swings, but the hit deals nothing (no damage, no knockback, no on-hit powers);
  a catalyst of the wrong type doesn't throw its cone.
- The action bar says why, e.g. *Your character can't use Claymore weapons*.

Which items are which type: the item tags `fulkor_lib:weapon/sword`, `weapon/claymore`, `weapon/polearm`,
`weapon/catalyst`, `weapon/bow`. They hold Fulkor Lib's own weapon items; your datapack can add any other item:
```json
// data/fulkor_lib/tags/item/weapon/claymore.json
{ "replace": false, "values": ["minecraft:netherite_axe"] }
```

- An item in no weapon tag is free for everyone (so vanilla swords stay usable unless you tag them).
- A character without a `weapon` (or with no genshin_info at all) can use everything.
- Holding a wrong weapon blocks hitting with the main hand and using the item in whichever hand you right-click with.
- An item you add to the claymore tag also Shatters Frozen targets. (The extra reach is only on Fulkor Lib's own items.)

### Refinements
Every weapon has a refinement rank from R1 to R5 (a new weapon is R1), shown in the tooltip under the stars as
"Refinement Rank 3". A rank can change the weapon's passive: its `description`, `stats` and `powers`. Damage and attack
speed never change.

**Refining in an anvil.** Put a weapon in the first slot and a copy of the same weapon in the second: the result is
the first one with both ranks added (R2 + R3 = R5), and the copy is used up. It costs 1 level per rank gained
(R2 + R3 costs 3). Two copies that would go past R5 give no result. The first weapon keeps its durability.

**`refinements` in the weapon file.** Keys are the ranks `"2"` to `"5"`; each can give `description`, `stats` and / or
`powers` (same format as the weapon's own fields). They replace that part at that rank. A rank that leaves a part
out uses the closest lower rank's, and R1 is the weapon's own fields. So listing only `"5"` keeps R1 to R4 the same:
```json
{
  "name": "Engulfing Lightning", "type": "polearm", "damage": 6, "attack_speed": 1.8, "rarity": 5,
  "description": [ "Burst: +40% Energy Recharge for 10 s.", "ATK +25% of Energy Recharge (at most +50% ATK)." ],
  "powers": [ "my_pack:engulfing_lightning/burst_er", "my_pack:engulfing_lightning/atk_from_er" ],
  "refinements": {
    "5": {
      "description": [ "Burst: +60% Energy Recharge for 15 s.", "ATK +50% of Energy Recharge (at most +120% ATK)." ],
      "powers": [ "my_pack:engulfing_lightning/burst_er_r5", "my_pack:engulfing_lightning/atk_from_er" ]
    }
  }
}
```
A power can also read the rank itself with the condition `fulkor_lib:weapon_refinement`, so one power covers several
ranks (above, `atk_from_er` stays in the R5 list and checks the rank inside):
```json
{
  "type": "apoli:action_over_time", "hidden": true, "interval": 10,
  "entity_action": {
    "type": "apoli:if_else",
    "condition": { "type": "fulkor_lib:weapon_refinement", "compare_to": 5 },
    "if_action":   { "type": "fulkor_lib:modify_attribute", "attribute": "atk", "operation": "percent", "amount": "min(1.2, 0.5 * attribute[fulkor_lib:energy_recharge])", "duration": 20, "id": "my_pack:engulfing_atk" },
    "else_action": { "type": "fulkor_lib:modify_attribute", "attribute": "atk", "operation": "percent", "amount": "min(0.5, 0.25 * attribute[fulkor_lib:energy_recharge])", "duration": 20, "id": "my_pack:engulfing_atk" }
  }
}
```
`/fulkor_lib weapon give <players> <weapon> [refinement]` gives a weapon at a rank (default 1).

### Condition `fulkor_lib:weapon_refinement` (entity)
The refinement rank of the Genshin weapon in a hand.
```json
{ "type": "fulkor_lib:weapon_refinement", "comparison": ">=", "compare_to": 3 }
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `compare_to` | 1-5 | yes | | The rank to compare with. |
| `comparison` | string | no | `>=` | `<`, `<=`, `>`, `>=`, `==` or `!=`. |
| `hand` | string | no | `mainhand` | `mainhand` or `offhand`. |
| `weapon` | weapon id or list | no | any | Only count these weapons. |

False when that hand holds no Genshin weapon (or another weapon than `weapon`).

### Condition `fulkor_lib:matching_weapon` (entity)
True when the entity holds a weapon of its own type (genshin_info `weapon`; an item in that type's tag).
```json
{ "type": "fulkor_lib:matching_weapon", "hand": "mainhand" }
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `hand` | string | no | `mainhand` | `mainhand`, `offhand`, `either` (one of the two hands is enough) or `both` (both hands must). |

False without genshin_info or without a `weapon` in it.

### Power `fulkor_lib:element_immunity`
Makes the holder immune to elements, in one of two ways. Works on players and mobs. Only Genshin elemental hits
count: vanilla fire, lava and the like aren't Pyro.
```json
{ "type": "fulkor_lib:element_immunity", "elements": ["pyro", "electro"], "immunity": "aura" }
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `elements` | list | yes | | Any of `pyro`, `hydro`, `electro`, `cryo`, `anemo`, `geo`, `dendro` |
| `immunity` | string | yes | | `aura` or `full` (below) |

**`aura`:** those elements never stay on the holder as an aura; everything else goes through.

- Hits of that element deal their damage and still react with an aura the holder already has: a Pyro-immune target
  with a Hydro aura hit by Pyro still Vaporizes (the Hydro is used up), but no Pyro aura is left behind.
- A reaction that would leave an aura of an immune element leaves none: Burning leaves no Pyro aura, Frozen doesn't
  freeze a target immune to Cryo or Hydro, Quicken leaves nothing on a target immune to Dendro or Electro.
- Swirl spreading an immune element does nothing to the holder. Crystallize works as usual.

**`full`:** hits of those elements do nothing: no damage, no aura, no reaction. Reaction damage of those
elements is blocked too: Overloaded for Pyro, Electro-Charged for Electro, Bloom / Hyperbloom / Burgeon for Dendro,
Swirl of that element..., and a Pyro-immune holder isn't set on fire by Burning.

- Use the power's Apoli `condition` to switch it on and off. An aura the holder already has goes away (within a
  second) once it becomes immune to it.
- Several of these powers add up; `full` on an element also counts as `aura` for it.

### Power `fulkor_lib:elemental_infusion`
Makes the holder's physical normal / charged / plunging attacks elemental (like Chongyun's or Diluc's infusions).
What it converts: player melee hits (any weapon or fist, sweep hits too), a bow's early (physical) arrow, and
physical `genshin_damage` hits of those categories. Hits that already have an element keep it.
```json
{
  "type": "fulkor_lib:elemental_infusion",
  "element": "pyro",
  "categories": ["normal_attack", "charged_attack", "plunging_attack"],
  "weapons": ["claymore"],
  "gauge": 1,
  "application_cooldown": 60,
  "condition": { "type": "apoli:sneaking" }
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `element` | string | no | the holder's genshin_info `element` | The element hits become. No element at all = the power does nothing. |
| `categories` | list | no | `["normal_attack", "charged_attack", "plunging_attack"]` | Which hits it converts (`normal_attack`, `charged_attack`, `plunging_attack`). Catalyst plunges are never converted. |
| `weapons` | list of weapon types | no | any (fists too) | Only while the main hand holds one of these types (`sword`, `claymore`, `polearm`, `catalyst`, `bow`). |
| `gauge` | number | no | `1` | The gauge converted hits apply. |
| `application_cooldown` | ticks | no | `60` (3 s) | Per target: how often converted hits may apply the element. Hits in between still deal elemental damage. `0` = every hit applies it. |

- Use the power's Apoli `condition` to turn it on only during a skill, while sneaking, with a resource above 0...
- Converted melee hits are Genshin normal attacks of the vanilla amount (crits, Sharpness... included): normal-attack
  DMG bonuses, the element's DMG bonus, the target's RES and DEF apply, and they can react. Knockback, sweeping,
  durability and enchantment effects work as usual.
- A blunt hit (axe, mace, claymore) that Shatters a Frozen target stays physical, so the Shatter still happens.
- Several infusion powers: the first one that matches the hit counts.

### Power `fulkor_lib:disable_attack`
The holder's attack (left click) does nothing: no damage, no knockback, no sweep, no enchantment effects, no
catalyst cone. The attack key still counts, so a power on `key.attack` (or `key.use`) can do a custom normal /
charged attack instead. Works for players.
```json
{
  "type": "fulkor_lib:disable_attack",
  "hide_swing": false,
  "allow_block_breaking": true,
  "block_use": "both",
  "allow_use": [{ "item": "minecraft:bread" }, { "tag": "minecraft:arrows" }],
  "condition": { "type": "fulkor_lib:matching_weapon" }
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `hide_swing` | boolean | no | `false` | `true` = the arm doesn't swing either. |
| `allow_block_breaking` | boolean | no | `true` | `false` = left click doesn't mine blocks either. |
| `block_use` | string | no | `none` | `none`, `mainhand`, `offhand` or `both`: right-click item use from that hand is refused (bows, crossbows, shields, tridents, food, potions, placing blocks...). Opening doors / chests still works. |
| `allow_use` | ingredient | no | nothing | Items that can still be used from a blocked hand: an `{"item": ...}`, a `{"tag": ...}`, or a list of them. |

- Use the power's Apoli `condition` to turn it on only while holding the right weapon, during a burst...
- Several of these powers: any one disables the attack, hides the swing or blocks a hand; mining stays allowed only
  if all of them allow it.

### Action `fulkor_lib:replace_held` (entity)
Puts an item in the player's selected hotbar slot and keeps the item that was there aside; that item comes back
when the replacement ends. The new item is bound: it can't be dropped, moved, swapped to the off hand or put in
a container, it doesn't break, and the hotbar stays locked on its slot. Players only.
```json
{
  "type": "apoli:active_self",
  "key": { "key": "key.origins.secondary_active" },
  "entity_action": {
    "type": "fulkor_lib:replace_held",
    "id": "my_pack:burst_blade",
    "weapon": "my_pack:burst_blade",
    "duration": 140,
    "toggle": false
  }
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `id` | id | yes | | Names this replacement (for `toggle`). |
| `weapon` | weapon id | one of the two | | A weapon from `fulkor_lib/weapon`. |
| `item` | item stack | one of the two | | Any item, e.g. `{"id": "minecraft:stick"}` (components allowed). |
| `duration` | ticks | no | `0` | How long it lasts; `0` = until it is ended. |
| `toggle` | boolean | no | `false` | `true` = if this `id` is already running, end it instead (run it again to take the item away). |

- One replacement at a time. Running it again while one runs (and not toggling it off) swaps the bound item and
  restarts the timer; the item kept aside stays the first one.
- **The kept weapon keeps working**: its stats, Base ATK, powers and refinement (also for `weapon_refinement`) still
  count as if it were held. The bound item gives its look, its own melee damage / attack speed and its weapon type
  (so a weapon file with `"type": "polearm"` and a sword model is a polearm that looks like a sword).
- It ends when: the duration runs out, `toggle` ends it, the on-field team character changes (swap or picker), the
  player dies (the kept item is back before the inventory drops), logs out (the kept item is back on the next join,
  also after a crash), or the bound item is gone (creative inventory, a placed / thrown item). Leaving the End keeps
  it. To make it last longer, run the action again (e.g. from a resource that ticks).
- A bound item found anywhere else (on the ground, another inventory) is deleted.

### Action `fulkor_lib:projectile_rain` (entity and bi-entity)
Things rain down around a spot, one after another, and every landing is a Genshin hit around where it lands. Only the
look falls (clients draw it): no real projectiles, so nothing can be picked up, blocked or pushed.
```json
{
  "type": "apoli:active_self",
  "genshin_hud": "burst",
  "key": "key.origins.secondary_active",
  "cooldown": 300,
  "entity_action": {
    "type": "fulkor_lib:projectile_rain",
    "follow": true,
    "count": 12, "interval": 3, "radius": 5, "height": 14, "fall_speed": 1.5, "slant": 20,
    "damage": { "amount": 2, "scaling": { "atk": 0.8 }, "element": "electro", "gauge": 1, "category": "burst" },
    "impact_radius": 2.5,
    "max_hits": 1,
    "look": {
      "item": { "id": "fulkor_lib:polearm", "components": { "fulkor_lib:weapon": "my_pack:musou_isshin" } },
      "display": "fixed", "rotation": [0, 0, 45], "scale": 1.2, "glint": true,
      "trail_particle": "minecraft:electric_spark",
      "impact_particle": "minecraft:flash",
      "impact_sound": "minecraft:entity.lightning_bolt.impact"
    }
  }
}
```
On a target instead (bi-entity), e.g. arrows falling on whoever you hit:
```json
{
  "type": "apoli:action_on_hit", "cooldown": 100,
  "bientity_action": {
    "type": "fulkor_lib:projectile_rain", "on": "target", "count": 6, "interval": 4, "radius": 3,
    "damage": { "amount": 3, "element": "cryo", "category": "normal_attack" },
    "impact_radius": 2, "max_hits": 2,
    "look": { "item": { "id": "minecraft:arrow" }, "trail_particle": "minecraft:snowflake" }
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `on` | string | `self` | `self` or `target` (bi-entity only): whose position is the center. The caster is always the one using it (the actor) |
| `follow` | boolean | `false` | `true` = the center moves with them while it rains; `false` = it stays where it started |
| `count` | 1-200 | `12` | How many drop |
| `interval` | ticks | `3` | Time between drops (`0` = all at once) |
| `radius` | blocks | `5` | Each drop lands on a random spot within this distance of the center |
| `height` | blocks | `14` | How high above its landing spot a drop starts |
| `fall_speed` | blocks per tick | `1.5` | How fast it falls |
| `slant` | degrees, 0-60 | `0` | Tilt of the fall (`0` = straight down); one random direction per rain |
| `damage` | object, required | | `amount` (number or expression), `scaling` (like `genshin_damage`), `element` (default: the caster's genshin_info element, else physical), `gauge` (`1`; `0` = no element applied), `category` (`none`) |
| `impact_radius` | blocks | `2.5` | Everything within this of a landing spot is hit |
| `max_hits` | 1-200 | `1` | How many times one entity can be hit by the whole rain |
| `include_self` | boolean | `false` | Can the caster be hit |
| `target_condition` | entity condition | anyone | Who can be hit |
| `bientity_action` | bi-entity action | none | Runs after each hit (actor = caster, target = the one hit) |
| `impact_action` | entity action | none | Runs at each landing spot (on an invisible marker there, gone after 10 s) |
| `look` | object | nothing drawn | How it looks, below |

**`look`** fields:

| Field | Default | Description |
|---|---|---|
| `item` | nothing | Any item stack (`{"id": ..., "components": ...}`), drawn with its model, pointed along its fall. A resource pack can give it any model |
| `display` | `none` | Which item view to draw it in: `none` (the raw model), `fixed` (item frame), `ground`, `gui`, `head`, `thirdperson_righthand`... 3D weapon models usually look right in `fixed` |
| `rotation` | `[0, 0, 45]` | `[x, y, z]` degrees turning the model after it is pointed along the fall. The default makes a flat item sprite's tip (its top-right corner) lead |
| `scale` | `1` | Size |
| `glint` | `false` | The enchantment shine |
| `trail_particle` | none | A particle left behind every tick: a plain id (`"minecraft:snowflake"`) or vanilla's full form (`{"type": "minecraft:dust", ...}`) |
| `impact_particle` | none | A few of these where it lands |
| `impact_sound` | none | A sound where it lands |
| `impact_effect` | none | An Effekseer effect (through AAA Particles) where it lands |

- The hits are the caster's normal Genshin hits: DMG bonuses, the element's bonus, RES, DEF and reactions apply, and
  `action_on_hit`, lifesteal and the hit events count them. Give an on-hit power a damage condition if it should only
  react to melee.
- Rain hits ignore invulnerability frames, so `max_hits` above 1 works even with drops close together. Party members
  and allies follow the usual rules.
- A drop lands on the first block below its spot (searched from 3 blocks above the center), so it works on slopes and
  in caves. The rain stops if the caster leaves or changes dimension. Up to 64 rains at once on a server.

### Plunging attacks: `fulkor_lib:plunging_attack` (entity action)
The player falls straight down from the air, hits whoever they touch on the way (the direct hit) and hits
everyone around the landing spot (the landing AoE). Players only.
```json
{
  "type": "origins:active_self",
  "key": { "key": "key.origins.quaternary_active" },
  "cooldown": 10,
  "entity_action": {
    "type": "fulkor_lib:plunging_attack",
    "fall_speed": 1.5,
    "aoe_radius": 3,
    "direct_damage": { "amount": 4, "scaling": { "atk": 0.5 } },
    "landing_damage": { "amount": 8, "scaling": { "atk": 1.0 } },
    "start_action": { "type": "fulkor_lib:play_pose", "parts": { "right_arm": { "pitch": -170 } }, "ticks": 20 },
    "land_action": { "type": "fulkor_lib:camera_shake", "strength": 2, "ticks": 6 }
  }
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `fall_speed` | number | no | `1.5` | Blocks per tick, 0.2 to 4. |
| `aoe_radius` | number | no | `2.5` | Landing AoE radius in blocks, 0 to 16. |
| `direct_damage` | object | no | none | The direct hit. Left out = no direct hit. |
| `landing_damage` | object | no | none | The landing AoE hit. Left out = no AoE damage (the landing still happens). |
| `start_action` | entity action | no | none | Runs on the player when the plunge starts (a pose, an effect...). |
| `land_action` | entity action | no | none | Runs on the player when a normal plunge lands. |
| `low_land_action` | entity action | no | `land_action` | Runs on the player when a low plunge lands. |

`direct_damage` and `landing_damage` take the damage fields of `fulkor_lib:genshin_damage`: `amount` (number or
expression, read on the player), `gauge` (default 1), `scaling`, `bientity_action` (actor = the player, target = the
one hit). There is no `element` or `category`: the category is always `plunging_attack`, the element comes from the
weapon (below).

**Starting.** The action does nothing unless all of these hold:

- the player has a `fulkor_lib:genshin_info` with a `weapon`, and holds that weapon type in the main hand (checked
  once, when the action runs);
- they are at least 3 blocks above the ground (not standing, swimming, flying, gliding or riding);
- they are not plunging already.

**Low and normal plunges.** A plunge that fell less than 5 blocks is a low plunge: its AoE radius and AoE damage
are halved. 5 blocks or more is a normal plunge. Landing on a ledge after a short fall counts as a low plunge.

**Hits.**

- The direct hit lands once per entity per plunge; the landing AoE once per entity. The landing hit ignores
  invulnerability frames, so an entity hit by both takes both.
- Element: physical, which `fulkor_lib:elemental_infusion` can convert (its default categories include
  `plunging_attack`). Catalysts plunge with the wielder's genshin_info element and are never infused.
- Sword, claymore and polearm plunges Shatter a Frozen target (whatever their element; the element is then not
  applied). Bow and catalyst plunges don't.
- Damage bonuses: `damage_bonus` + `plunging_attack_damage_bonus`, then the usual element, RES and DEF rules.

**Weapon shapes.** The direct hitbox is the player's own box (0.6 wide, 1.8 tall), grown on every side (up and down
too), then stretched toward where they faced when the plunge started, and down by `fall_speed` so nothing is skipped
between two ticks. Measured from the player's center:

| Weapon | Grown | Stretched forward | Reach to the sides / behind | Reach in front | Landing |
|---|---|---|---|---|---|
| Sword | 0.5 | 0.75 | 0.8 | 1.55 | |
| Polearm | 0.4 | 1.75 | 0.7 | 2.45 | |
| Claymore | 0.6 | 1.25 | 0.9 | 2.15 | |
| Bow | 0.15 | 0.25 | 0.45 | 0.7 | 8 yellow arrows rain down one by one over 0.5 s on random spots in the AoE |
| Catalyst | | | no direct hit | | |

The box can't turn, so facing diagonally makes it a little larger than facing straight along an axis. The bow's
arrows are only a look: they pass through entities, deal no damage and are gone two seconds after landing.

**Looks.** Apart from the bow's arrows, a plunge has no landing particles or sounds of its own: add them with
`land_action` / `low_land_action` (for example `apoli:spawn_particles`, `apoli:play_sound` or
`fulkor_lib:play_effect`). Looks you reuse on many characters fit well in a function called from those actions.

The landing AoE counts an entity when any part of its hitbox is within `aoe_radius` of the player's feet and up to 1.5
blocks above or below. The AoE radius is the power's `aoe_radius`, so give each character the size that fits its weapon.

**Fall damage.** While plunging: none for a fall of 10 blocks or less. Above that only the blocks after the first 10
count, then halved: a 15-block plunge hurts like a 5-block fall, halved. The low plunge (under 5 blocks: half radius and damage) is a separate rule.

**Ending early.** Water, lava, an elytra, a mount, creative flight, death or 10 seconds end the plunge with no AoE
and no `land_action`.

Condition `fulkor_lib:plunging` (entity, no fields): the entity is plunging right now. Server side only.

### Sounds

- **Reactions**: every reaction plays `fulkor_lib:reaction.<reaction>` where it happens (Bloom when its core explodes,
  Hyperbloom where the core hits, Burgeon where it explodes); heard within 16 blocks ("Players" slider).
- **Domains**: `fulkor_lib:domain.enter` plays to each player sent into a domain (a domain can set its own
  `enter_sound`).
- **Teams**: `fulkor_lib:team.swap` plays where the player is when they swap characters (16 blocks, "Players"
  slider); `fulkor_lib:team.picker_open` plays only to the player whose team picker opens. The picker's and the
  artifact menu's buttons use Minecraft's normal button click.
- A sound with no file is silent. A resource pack adds or replaces one with `assets/fulkor_lib/sounds.json`:
```json
{ "reaction.swirl": { "replace": true, "sounds": [ { "name": "my_pack:swirl", "volume": 0.8 } ] } }
```
  with the file at `assets/my_pack/sounds/swirl.ogg` (Ogg Vorbis, mono, so it comes from where it happens).

### Death messages
Every Fulkor Lib damage type has its death message: "<player> was defeated by Pyro damage", "... from <attacker>"
when someone or something dealt it, and "... using <item>" when they held a renamed item. A resource pack can reword
them (`death.attack.fulkor_genshin_pyro`, `.player`, `.item`, and the same for every element, reaction and physical).

---
