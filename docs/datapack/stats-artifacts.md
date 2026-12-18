# Stats and artifacts

## 12. Stats

Every living entity (players and mobs) has the Genshin stats as attributes named `fulkor_lib:<stat>`. Anything that
works with attributes works with them: item `attribute_modifiers`, enchantments, Apoli's `apoli:attribute` power and
attribute condition, `/attribute`, and the actions below.

**How a stat is totalled** (different from vanilla attributes, so the flat part isn't multiplied):
`total = base x (1 + percent modifiers) + flat modifiers`. Example: ATK base 100, +20% ATK, +30 ATK = 150.
The `base` operation adds to the base itself, so percent modifiers multiply it too (a weapon's Base ATK): base 100

+ 10 base ATK, +20% = 132.
To add base from a power use `fulkor_lib:modify_attribute` with `"operation": "base"` (`apoli:attribute` can't: its modifiers
count as flat). With `/attribute`, a modifier whose id path starts with `base/` counts as base:
`/attribute @s fulkor_lib:atk modifier add fulkor_lib:base/my_buff 10 add_value`.
`/attribute`, Apoli and the mod all see this same total. Players see their characters' stats in the team picker
(right-click a slot: [the stat sheet](teams.md#the-stat-sheet)); `/attribute <target> fulkor_lib:<stat> get` reads one total.

**Stats in `apoli:attribute` and other Apoli modifiers.** Use the operation names the origin creator lists; the
vanilla names work too (Apoli treats them as aliases):

| Operation (creator name) | Also accepted | On a Fulkor stat |
|---|---|---|
| `add_base_early` (or `add_base_late`) | `addition`, `add_value` | flat: +amount, not multiplied by percent bonuses |
| `multiply_base_additive` | `multiply_base`, `add_multiplied_base` | percent: + amount x base (0.2 = +20%) |
| `multiply_total_multiplicative` | `multiply_total`, `add_multiplied_total` | total x (1 + amount) |

For % stats (Energy Recharge, DMG bonuses, RES...) use `add_base_early`: 0.2 = +20%. Despite its name,
`add_base_early` does not add to a stat's base; for that use `modify_attribute` with `"operation": "base"`.
Apoli's other operations (`set_base`, `min_*`, `max_*`, `add_total_*`, `standard_*`) work out their amount with the
vanilla formula, so on Fulkor stats the result is not what they promise; use them on vanilla attributes only.

**% stats** are fractions: `0.466` = 46.6%. Add to them with a flat amount (`"amount": 0.466`).

**Percent modifiers add up with each other** (they don't stack multiplicatively): two +20% ATK buffs = +40% of the
base, not 1.2 x 1.2. They only multiply the base, never the flat part.

| Stat | Default | What it does now |
|---|---|---|
| `atk` | 0 | Only through `genshin_damage` `scaling` |
| `def` | 0 | `scaling`; reduces Genshin damage taken: `DEF / (DEF + 80)` vs elemental hits, half that vs reaction damage (below) |
| `hp` | 0 | Max health: every full 5 HP = half a heart, on top of the normal 10 hearts (4 HP adds nothing, 5-9 half a heart, 10 a heart); gained hearts show up at once, lost ones 1.5 s later (so stats being rebuilt on join, respawn or a team swap never cut your health); also `scaling` (uses the exact HP) |
| `elemental_mastery` | 0 | `scaling`; Vaporize / Melt / Aggravate / Spread (below); other reactions not decided yet |
| `energy_recharge` | 0 | Scales energy gained through `fulkor_lib:modify_energy` (x (1 + value); turn it off per action). Your own powers can read it too |
| `damage_bonus` | 0 | Additive bonus on every hit the entity deals (not reaction damage) |
| `normal_attack_damage_bonus` | 0 | Additive bonus on normal attacks (incl. every player melee hit) |
| `charged_attack_damage_bonus` | 0 | Additive bonus on charged attacks |
| `plunging_attack_damage_bonus` | 0 | Additive bonus on plunging attacks (`fulkor_lib:plunging_attack`) |
| `skill_damage_bonus` | 0 | Additive bonus on `"category": "skill"` hits |
| `burst_damage_bonus` | 0 | Additive bonus on `"category": "burst"` hits |
| `<element>_damage_bonus` | 0 | Part of the element multiplier on that element's hits (pyro, hydro, electro, cryo, anemo, geo, dendro; `physical_damage_bonus` for non-elemental melee hits) |
| `<element>_resistance` | 0 | A negative elemental damage bonus on hits the entity takes (not reaction damage). Also `physical_resistance` |
| `res_pen` | 0 | Lowers the target's RES: 1% removes 1%; below 0 RES, each further 1% counts half |
| `def_ignore` | 0 | Ignores that share of the target's DEF (0.4 = 40%, max 100%) |
| `shield_strength` | 0 | Multiplies the HP of `genshin_shield` shields this entity gives (7 HP, +100% = 14); counts half for Crystallize shields (+100% = +50%). Nothing else |
| `healing_bonus` | 0 | Multiplies `genshin_heal` healing this entity does. No other healing |
| `vaporize_damage_bonus`, `melt_damage_bonus` | 0 | Added inside the Vaporize / Melt multiplier (below) |
| `aggravate_damage_bonus`, `spread_damage_bonus` | 0 | Multiplies the base +2 of Aggravate / Spread (not the EM part) |
| `shatter_damage_bonus` | 0 | Added inside the Shatter multiplier |
| `overloaded_damage_bonus`, `electro_charged_damage_bonus`, `swirl_damage_bonus`, `bloom_damage_bonus`, `hyperbloom_damage_bonus`, `burgeon_damage_bonus` | 0 | That reaction's damage, see the formulas below |

**Damage formula for elemental hits** (genshin_damage) and melee:
`((base + stat scaling) + flat bonuses) x (1 + additive bonuses) x multipliers`

- flat: Aggravate / Spread: `2 x (1 + Aggravate/Spread DMG bonus) + 5 x EM / (1200 + EM)`: the bonus only multiplies
  the base 2 (800 EM, +20% = 2 x 1.2 + 2 = 4.4)
- additive: `damage_bonus`, the category's bonus, Superconduct +15%
- multipliers:
  - the element multiplier: `1 + attacker's elemental DMG bonus - target's RES after RES pen`. RES can go
    negative (then it adds damage, like an elemental DMG bonus); only the whole multiplier stops at 0 (e.g. 200% RES).
    RES after pen = `RES - pen`, and if that is below 0 it counts half (RES 10%, pen 30% -> -20% / 2 = -10% RES = +10% damage).
  - **Vaporize / Melt**: `base x (1 + 2.78 x EM / (1400 + EM) + Vaporize/Melt DMG bonus)` (base x2 or x1.5;
    800 EM = +101%). The hit's normal DMG bonuses multiply with it.
  - **Shatter**: `1.25 x (1 + 1.2 x EM / (1400 + EM) + Shatter DMG bonus)` (geo and axe/mace versions).
  - **DEF** (the target's): `x (1 - reduction)`, reduction = `DEF / (DEF + 80)` with DEF after the attacker's
    `def_ignore` (`DEF x (1 - def_ignore)`). Diminishing: every extra point is worth less, it never reaches 100%.
    Elemental and physical Genshin hits (`genshin_damage`), not vanilla hits (vanilla armor handles those).

| DEF | vs elemental | vs reaction damage (half) |
|---|---|---|
| 20 | 20% | 10% |
| 50 | 38.5% | 19.2% |
| 80 | 50% | 25% |
| 100 | 55.6% | 27.8% |
| 150 | 65.2% | 32.6% |
| 200 | 71.4% | 35.7% |
| 300 | 78.9% | 39.5% |

DEF ignore matters more the more you have: 100 DEF with 40% ignore = 60 DEF (55.6% -> 42.9%); with 90% ignore = 10 DEF
(-> 11.1%).

**After the Genshin formula** (every Genshin hit): Apoli `modify_damage_*`, then shields (raw HP), then vanilla armor
and toughness, Protection enchantments (elemental hits; reaction damage skips enchantments, and Shatter / Superconduct
damage also skips armor), the Resistance effect, absorption hearts.

**Reaction damage** (the reaction's own hit; EM and the bonus are the attacker's, i.e. who caused the reaction;
"bonus" = that reaction's DMG bonus stat; the attacker's normal DMG bonuses and the target's RES don't apply; the
target's DEF does, at half strength):

| Reaction | Base | Formula |
|---|---|---|
| Electro-Charged | 2 (twice) | `base x (1 + bonus) + EM / 500` |
| Overloaded | 6 | `(base + EM / 200) x (1 + bonus)` |
| Swirl | 3 | `(base + EM / 300) x (1 + bonus / (2 - EM / 600))`: the bonus is more effective with more EM (half at 0 EM, two thirds at 300, full from 600 EM) |
| Bloom (core explosion) | 2 | `base x (1 + bonus) + EM / 300` |
| Hyperbloom, Burgeon | 3 | `base x (1 + bonus) + EM / 250` |

Bloom's explosion and Burgeon also hit the one who caused them, at 50%. When a player's cores go over 4, the oldest
one explodes right away (a normal Bloom explosion) instead of vanishing.

### Action: `fulkor_lib:modify_attribute` (entity action)

Adds, removes or sets a buff on any attribute: the Fulkor stats from the table above and vanilla or other mods'
attributes.

```json
{ "type": "fulkor_lib:modify_attribute", "attribute": "elemental_mastery", "amount": 100, "duration": 200, "id": "my_origins:em_buff" }
{ "type": "fulkor_lib:modify_attribute", "attribute": "atk", "operation": "percent", "amount": 0.1, "duration": 200, "id": "my_origins:rage", "stacks": 3, "timer": "shared" }
{ "type": "fulkor_lib:modify_attribute", "attribute": "def", "operation": "percent", "amount": -0.3, "duration": 100, "id": "my_origins:def_shred" }
{ "type": "fulkor_lib:modify_attribute", "attribute": "minecraft:generic.movement_speed", "operation": "percent", "amount": 0.2, "duration": 100, "id": "my_origins:haste" }
{ "type": "fulkor_lib:modify_attribute", "mode": "remove", "attribute": "atk", "id": "my_origins:rage", "stacks": 1 }
{ "type": "fulkor_lib:modify_attribute", "mode": "set", "attribute": "atk", "amount": 120 }
```

| Field | Modes | Required | Default | Description |
|---|---|---|---|---|
| `attribute` | all | yes | | A stat name from the table (`atk`, `em`, `fulkor_lib:atk`), or any attribute id with its namespace (`minecraft:generic.movement_speed`; `minecraft:movement_speed` also finds it) |
| `mode` | | no | `add` | `add`, `remove` or `set` |
| `amount` | add, set | add, set: yes | | Number or Apoli expression, read on the entity. Negative = a debuff (`add`); the new base value (`set`) |
| `operation` | add, remove | no | add: `flat`; remove: every operation | `flat`, `percent` (of the base: 0.2 = +20%), `multiply_total` (x (1 + amount)) or `base` (added to the base, so percent bonuses multiply it; Fulkor stats only) |
| `duration` | add | no | permanent | Ticks (20 = 1 s) each stack lasts. Left out or 0 = permanent until removed (or until death) |
| `id` | add, remove | add, remove: yes | | Names the buff. Uses with the same id (on the same attribute and operation) stack on one buff |
| `stacks` | add, remove | no | add: `1`; remove: all | `add`: the most stacks the buff can have (1 to 40). `remove`: how many stacks to remove |
| `timer` | add | no | `individual` | `individual`: each stack runs out on its own. `shared`: one timer for all stacks |
| `scope` | add | no | `personal` | Teams only ([section 26](teams.md#26-teams-experimental)): `personal` = the active character's buff, `team` = every character's, `others` = every character but the giver |

**Stacking (`add`).** A buff is one attribute + operation + id: `atk` + `flat` and `atk` + `percent` with the same
id are two separate buffs, each with its own stacks and timer. Each use adds one stack, with its own `amount`; the
attribute gets the sum of the stacks. With `stacks: 1` (the default) a new use replaces the old one.

- At the maximum, `individual` drops the oldest stack and adds the new one.
- `shared`: every use resets the timer of all stacks to the longer of the time left and the new `duration`. At the
  maximum the oldest stack is swapped for the new one, so the count stays at the maximum.

**Removing (`remove`).** Needs `attribute` and `id`; `amount` and `duration` are ignored. Stacks go oldest first.

- With `operation`: only that buff (attribute + operation + id).
- Without `operation`: every buff with that id on that attribute (`flat`, `percent`... alike); `stacks` then counts
  for each of them.
- Without `stacks`: the whole buff.
- If the entity has no buff with that id, a modifier with that id from somewhere else (an item, `/attribute`) is
  removed instead.

**Setting (`set`).** Sets the attribute's base value (what `percent` multiplies), like
`/attribute ... base set`. Saved by Minecraft; no `id`, `duration` or stacks. It does not undo itself.

**Logout, restart, unloading, death.** Buffs are saved with the entity. While a player is offline, the server is
off, or a mob's chunk is unloaded, timers pause; they go on when it is back. Death ends every buff (timed and
permanent). A player coming back from the End keeps them. An attribute that no longer exists (its mod was removed)
is skipped.

### Action: `fulkor_lib:apply_power` (entity action)

Gives a power for a while.

```json
{ "type": "fulkor_lib:apply_power", "power": "my_origins:burning_aura", "duration": 200, "id": "my_origins:burning_aura_buff" }
```

| Field | Required | Default | Description |
|---|---|---|---|
| `power` | yes | | The power's id |
| `duration` | no | until removed | Ticks. Left out or 0 = until removed or death |
| `id` | yes | | Names this use. It is also the power's source |
| `scope` | no | `personal` | Teams only ([section 26](teams.md#26-teams-experimental)): `personal` = only while the character that was active is on field, `team` = always, `others` = for every character but that one |

- The same `id` again refreshes the time: the longer of the time left and the new `duration` is kept. With a
  different `power`, the old power is removed and the new one given.
- Removing it early: `apoli:revoke_power` with `"source"` set to the `id`, `apoli:revoke_all_powers` with that
  source, or `/apoli:power revoke <targets> <power> from <id>`.
- If the entity already has the power from another source (its origin...), that copy stays when this one ends.
- Logout, restart, unloading and death: as for `modify_attribute` (timers pause; death removes the power).

### Shields

- An entity can have up to 2 shields at once, stacked. The newest shield takes the damage first; what it
  can't hold carries over to the next one; what's left when both are broken goes through as a normal hit (reduced by
  armor as usual). A third shield pushes out the oldest.
- Only one Crystallize shield at a time: a new one replaces the old Crystallize shield (other shields stay).
- Shields soak raw damage (no armor, enchantments or effects), and the holder counts as not hit (no knockback,
  no hurt sound). Elements still apply.
- **Elemental shields** take 20% less damage from their own element (every elemental shield).
- The giver's shield strength multiplies the shield's HP.
- Invulnerability frames for the whole stack, like vanilla's: for 10 ticks after a soaked hit, an equal or smaller
  hit is ignored (nothing drained, no element, no reaction), a bigger one drains only the difference. Reaction damage
  always goes through.
- **On screen (players):** each shield shows as a shield icon left of the hotbar (left of the off-hand slot when it
  holds something), the newest nearest the hotbar, at most 3 icons. The band around the icon's inner box fills from
  the bottom in the shield's colour (its element's colour, gold for a shield without an element) by how much of its
  HP is left; the inner box shows the HP left as a whole number (rounded up; shown as 99 at most, the shield itself
  can hold more). Hidden while a menu is open. Memosprites show their shields as layers over the health arc of their HUD circle (see the memosprite HUD); other mobs' shields are not shown.

### Actions: `fulkor_lib:genshin_heal` and `fulkor_lib:genshin_shield` (entity and bi-entity)

As a bi-entity action the actor heals / shields the target (the actor's stats and bonus count); as an entity action
the entity does it to itself. Both take the same `scaling` as `genshin_damage`.

```json
{ "type": "fulkor_lib:genshin_heal", "amount": 2, "scaling": { "hp": 0.05 } }
{ "type": "fulkor_lib:genshin_shield", "amount": 4, "scaling": { "def": 0.5 }, "duration": 200, "id": "my_origins:skill_shield", "element": "geo" }
```

| Field | Action | Required | Default | Description |
|---|---|---|---|---|
| `amount` | both | yes | | Number or Apoli expression. Heal: can be negative (takes health away like `apoli:heal`, can kill; creative and spectator players are skipped). Shield: HP |
| `scaling` | both | no | none | % of the user's ATK / DEF / HP / EM added to `amount` first; each value a number or an expression |
| `duration` | shield | yes | | Ticks (20 = 1 s) |
| `id` | shield | no | none | A shield with the same id replaces this one instead of stacking |
| `element` | shield | no | `none` | pyro, hydro, electro, cryo, anemo, geo, dendro: an elemental shield, 20% less damage from that element |

- Heal: `(amount + scaling) x (1 + healing_bonus)`. Shield HP: `(amount + scaling) x (1 + shield_strength)`.
- Shields follow the shield rules above (up to 2, newest soaks first, ...).
- Players see their shields as shield icons left of the hotbar (see "On screen" under [Shields](#shields)).

### Action: `fulkor_lib:set_health` (entity and bi-entity)
Sets health to an exact value. Not a heal and not a hit: no armor, shields, Healing Bonus, scaling, healing events,
heal numbers, hurt animation or sound.

| Field | Type | Default | Description |
|---|---|---|---|
| `amount` | number or expression, required | | The health to set. Read on the entity whose health changes (`health`, `max_health`, `resource(...)`...) |
| `can_kill` | boolean | `false` | `false`: never goes below half a heart (0.5). `true`: 0 or less kills (like `/kill`, shields don't stop it) |

- Never above max health.
- Bi-entity: the target's health is set (in expressions `target_` / `actor_` read either side).
- Creative and spectator players are never lowered.

**Example: rewind to the HP you had 10 seconds ago.** Apoli can keep a number for later in a hidden resource:
`change_resource` with `"operation": "set"` stores any expression value (here `health`), and `resource(...)` reads it
back.
```json
// my_pack:saved_hp
{ "type": "apoli:resource", "min": 0, "max": 1024, "hidden": true, "hud_render": { "should_render": false } }

// my_pack:rewind
{
  "type": "apoli:active_self", "key": "key.origins.primary_active", "cooldown": 240,
  "entity_action": { "type": "apoli:and", "actions": [
    { "type": "apoli:change_resource", "resource": "my_pack:saved_hp", "change": "health", "operation": "set" },
    { "type": "apoli:delay", "ticks": 200,
      "action": { "type": "fulkor_lib:set_health", "amount": "resource(my_pack:saved_hp)" } }
  ] }
}
```
Apoli's delays aren't saved: leaving the world during the 10 seconds cancels the rewind.

---

## 13. Artifacts

Artifacts are items with 5 pieces (Flower, Plume, Sands, Goblet, Circlet). Every artifact belongs to an
**artifact set** (a JSON file) and has 4 substats. You wear them in the artifact menu, not on your body.

**The artifact menu** (Controls > Fulkor Lib > *Open Artifacts*; the key ships unbound, bind it yourself; or
`/fulkor_lib artifact open`):

- **Only Genshin characters wear artifacts:** without a `fulkor_lib:genshin_info` power the menu doesn't open, and
  artifacts already in it give nothing (they stay stored and work again once you are a Genshin character).
- Rows 1-4 on the left: Flower, Plume, Sands, Goblet, Circlet (each slot only takes its own piece), with a weapon
  slot in front. Without a team only row 1 counts (stats and set bonuses); with a team, each row belongs to that
  team slot's character (see [Teams](teams.md#26-teams-experimental)).
- 4 Storage rows on the right: any artifacts, to swap by hand.
- The Bag button (right of the Storage title) opens the Artifacts Bag: 500 more artifact slots, 50 per page
  (10 pages: the < > buttons or the mouse wheel), the inventory below, Back returns to the artifact menu. Shift-click
  moves artifacts between the bag and the inventory. Domain rewards that don't fit in the inventory go here.
- **Extras** (in the bag) opens two side panels:
  - **Filter** (left): a search box (the button next to "Filter" picks what it looks in: Set + Name, only the
    **Set** name, or only the piece's Name like "Thunderbird's Mercy"), one piece, up to two substats each with a minimum level (1-5), and a
    minimum total of all four substat levels. The bag then pages over the matching artifacts only ("N found");
    **Clear filter** shows everything again. Left-click a button = next choice / +, right-click = previous / -.
  - **Conversion** (right): 16 slots (shift-click in the bag sends artifacts there while it's open) and a mode:
    **To Primogems** = every artifact is destroyed and each has a 3% chance to give 1 Primogem; To Artifacts = pick a
    set, then every 4 artifacts become 1 new random piece of that set (only multiples of 4; the new ones appear in the
    slots). Closing Extras or the bag puts whatever is left in the slots back into the bag.
- Artifacts in the menu are saved with the world, never on the player: dying never loses them (any keepInventory).
- Under the rows, the menu lists the sets the counting row has 2+ pieces of.

**Getting artifacts**: domain rewards (`artifact` drops, section 20) and `/fulkor_lib artifact give`. A new artifact
always has 4 different random substats, all at level 1. There are no main stats.

**An artifact as a plain item** (loot tables, `/give`, shops): the items are `fulkor_lib:artifact_flower`, `_plume`,
`_sands`, `_goblet` and `_circlet`, with the component `fulkor_lib:artifact`: `set` (the set id) and `substats` (up to
4 of `{ "stat": <substat id from the Substats list below>, "level": 1-5 }`):
```
/give @s fulkor_lib:artifact_flower[fulkor_lib:artifact={set:"my_pack:my_set",substats:[{stat:"fulkor_lib:atk_percent",level:2},{stat:"fulkor_lib:elemental_mastery",level:1}]}]
```

**Set bonuses**: 2 pieces of a set in the Equipped row give its `two_piece` bonus, 4 give `four_piece` too (so 4 + 1
off-piece works). A bonus can give stats and powers: the powers are any Apoli powers, given while the bonus is
active and taken away when it isn't (source `fulkor_lib:artifact_set`), so a bonus can be anything a power can do.

### Substats
The 12 Genshin enchantments are the substats (tag `fulkor_lib:artifact`; their values come from their JSON in
`data/fulkor_lib/enchantment`, so they're data-driven). They're stored on the artifact itself, not as vanilla
enchantments: no glint, the grindstone and anvils can't touch them.

| Substat (enchantment id) | Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
|---|---|---|---|---|---|---|
| `atk_percent` | ATK % | 3% | 4% | 8% | 12% | 25% |
| `def_percent` | DEF % | 5% | 8% | 12% | 20% | 35% |
| `hp_percent` | HP % | 8% | 10% | 13% | 20% | 30% |
| `elemental_mastery` | EM (flat) | 12 | 25 | 40 | 65 | 100 |
| `atk` | ATK (flat) | 0.4 | 1 | 1.8 | 2.8 | 4 |
| `def` | DEF (flat) | 3 | 6 | 10 | 16 | 25 |
| `hp` | HP (flat) | 1 | 2.5 | 5 | 9 | 15 |
| `damage_bonus` | DMG Bonus | 1% | 2.2% | 3.5% | 6.8% | 10% |
| `energy_recharge` | Energy Recharge | 5% | 10% | 15% | 20% | 25% |
| `all_res` | every element's RES (not physical) | 1% | 1.4% | 2% | 3.2% | 5% |
| `healing_bonus` | Healing Bonus | 1% | 2.2% | 4% | 6.5% | 10% |
| `shield_strength` | Shield Strength | 1% | 1.4% | 2% | 3.2% | 5% |

### An artifact set
`data/<namespace>/fulkor_lib/artifact_set/<name>.json`, id `<namespace>:<name>`. Example (see also the step-by-step [guide](../guide/index.md)):
```json
{
  "name": "My Set",
  "pieces": {
    "flower": "My Flower", "plume": "My Plume", "sands": "My Sands",
    "goblet": "My Goblet", "circlet": "My Circlet"
  },
  "two_piece": {
    "description": "Electro DMG Bonus +15%",
    "stats": [ { "stat": "electro_damage_bonus", "amount": 0.15 } ]
  },
  "four_piece": {
    "description": "Using your Elemental Burst gives +20% ATK for 10 s",
    "powers": [ "my_pack:artifacts/my_set_four" ]
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | string, required | | The set's name (tooltips, menu) |
| `pieces` | piece -> name | `<name> Flower`... | Each piece's item name |
| `two_piece` / `four_piece` | bonus | none | Given while 2 / 4 of its pieces are equipped |
| `random_drops` | boolean | `true` | `false` = left out when a domain drop says `"sets": "all"` |
| `convertible` | boolean | `true` | `false` = can't be picked in the Artifacts Bag's Conversion |

**A bonus:**

| Field | Type | Description |
|---|---|---|
| `description` | string | Shown in every piece's tooltip ("2-Piece: ...") |
| `stats` | list of `{ "stat", "amount", "operation" }` | Stat names as in `modify_attribute`; operation `flat` (default), `percent` (of the base), `multiply_total` or `base`. For % stats like `electro_damage_bonus` use flat 0.15 = +15% |
| `powers` | list of power ids | Apoli powers held while the bonus is active. They can be any power: `action_on_ability`, `action_on_reaction`, `apoli:attribute` with conditions... |

The 4-piece power (`data/my_pack/powers/artifacts/my_set_four.json`); it doesn't need to be in
any origin:
```json
{
  "type": "fulkor_lib:action_on_ability",
  "ability": "burst",
  "entity_action": {
    "type": "fulkor_lib:modify_attribute", "attribute": "atk", "amount": 0.2, "operation": "percent", "duration": 200,
    "id": "my_pack:my_set_four"
  }
}
```

### Looks (textures)
Each piece has a placeholder texture. A set gets its own look with a resource pack model per piece:
`assets/<set namespace>/models/item/artifact/<set name>/<piece>.json`, e.g.
`assets/my_pack/models/item/artifact/my_set/flower.json`:
```json
{ "parent": "minecraft:item/generated", "textures": { "layer0": "my_pack:item/artifact/my_set/flower" } }
```
with the texture at `assets/my_pack/textures/item/artifact/my_set/flower.png`. A piece without a model has no texture. (Resource pack changes need F3+T.)


### Commands (op)

- `/fulkor_lib artifact give <players> <set> [piece|random]`: 4 random level 1 substats, like a real drop.
- `/fulkor_lib artifact give <players> <set> <piece> <s1> <s2> <s3> <s4>`: exactly these substats (e.g. `fulkor_lib:atk_percent`), level 1.
- `/fulkor_lib artifact sets`: every loaded set. `/fulkor_lib artifact open [player]`: opens the artifact menu.

### Condition `fulkor_lib:artifact_set`
Entity condition: wears at least `pieces` (default 2) of `set` in the Equipped row. Server side only (on the client
it's always false).
```json
{ "type": "fulkor_lib:artifact_set", "set": "my_pack:my_set", "pieces": 4 }
```

### Enhancing (in the artifact menu)

The artifact menu has an Enhance row under the storage rows (right side): put an artifact in its first slot and a
**catalyst** in the second, then press Enhance (it shows the level cost). The line under it says what the catalyst does, or why it
can't (needs level 15, no level-ups left...).
Whatever is left in the two Enhance slots goes back to your inventory when you close the menu.

| Catalyst | What it does | Cost |
|---|---|---|
| Gold block | One random substat +1 level (max 4 level-ups per artifact, max level 5) | 1 level |
| Diamond block | All substats back to level 1 | 2 levels |
| Emerald block | All back to level 1 and all 4 rerolled (4 new random substats) | 10 levels |
| Nether star | All back to level 1, then one random substat straight to level 5 | 15 levels |

- Every action needs you to be level 15 or more (and to have the cost; not in creative), and uses up 1 catalyst.
- (The Genshin Enchanting Table block is gone: enhancing moved here. Placed tables disappear from old worlds.)

---
