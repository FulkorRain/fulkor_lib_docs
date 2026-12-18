# Fields

## 27. Fields

A field is an invisible area placed in the world for a while: it runs actions on whoever is inside, when they
walk in, when they walk out, and at its centre. No entity is involved (no armor stand), so it costs nothing visible
and only searches the area when it needs to.

In every action and condition of a field, the actor is the field's owner (who cast it) and the target is the
entity it acts on. The field itself is never an entity.

### Action `fulkor_lib:cast_field` (entity and bi-entity)

Entity action: the entity casts it at itself and owns it. Bi-entity action: two separate choices, who owns it
(`owner`) and where it goes (`on`); both default to the actor.

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | string | none | Names the field (any text, e.g. `"my_pack:healing_circle"`). Needed for `max_count` and `stack` |
| `category` / `categories` | string / list of strings | none | Groups across ids (e.g. `"buffing"`, `["damaging", "debuffing"]`), for removing / checking many kinds at once |
| `max_count` | integer | `0` (no limit) | Per owner and per id. Casting past it removes the oldest; at the limit the oldest is recast in place (moved, timer back to 0, nobody leaves and re-enters) |
| `shape` | `sphere`, `cube`, `cylinder`, `sphere_hollow`, `cube_hollow`, `cylinder_hollow` | `sphere` | Like `apoli:area_of_effect`'s shapes (plus `cylinder`). Hollow = only a shell `hollow_thickness` thick: the middle is outside |
| `radius` | number, `[x, y, z]` or `{ "x", "y", "z" }` | `3` | Like `area_of_effect`: how far the shape reaches each way from the centre, per axis (0.1 to 64). The y value is HALF the height: `[4, 1.5, 4]` is 8 wide and 3 tall. A cylinder uses x / z sideways (an ellipse if they differ) and y up and down |
| `hollow_thickness` | number | `1` | Hollow shapes: how thick the shell is (as thick as a radius or more = the whole shape) |
| `offset` | `[x, y, z]` or `{ "x", "y", "z" }` | `[0, 0, 0]` | Moves the centre from where it was cast |
| `on` | `self` (or `actor`), `target` | `self` | Bi-entity: where it goes |
| `owner` | `self` (or `actor`), `target` | `self` | Bi-entity: who owns it (the actor of its actions, whose `remove_field` / `field_owner` / `max_count` it counts for, whose death or logout ends it) |
| `duration` | ticks | `100` | How long it lasts. `0` = until removed |
| `follow` | boolean | `false` | Moves with the entity it was cast at |
| `include_owner` | boolean | `true` | `false` = the owner is never a target (entry, leaving, field action) |
| `target_condition` | entity condition | none | Who counts as inside |
| `bientity_condition` | bi-entity condition | none | Owner (actor) and entity (target): who counts as inside |
| `entry_action` | bi-entity action | none | Someone comes inside |
| `leaving_action` | bi-entity action | none | Someone leaves: walks out, stops passing the conditions, dies, logs out, changes dimension, or the field ends |
| `field_action` | bi-entity action | none | Runs on everyone inside every `ticks` |
| `ticks` | ticks | `20` | How often `field_action` runs (the first time `ticks` after casting) |
| `max_targets` | integer | `0` (everyone) | `field_action` only acts on this many |
| `targeting` | `none`, `nearest`, `farthest`, `random` | `none` | With `max_targets`: which ones (by distance to the centre). `none` = whoever is found first, no sorting |
| `stack` | boolean | `false` | `false`: fields with the same `id` act on one entity once per tick (two of the same healing circle don't heal twice). `true`: each acts |
| `stack_entry_leaving` | boolean | `false` | With `stack` false: entry and leaving also count once per `id`. Inside two of them = one entry; leaving one while still in the other = no leaving yet; leaving the last = the leaving action. (A buff given on entry and taken on leaving then stays while any of them covers you) |
| `tick_action` | block action | none | Runs once at the centre every `tick_interval`, whether anyone is inside or not (particles, sounds) |
| `tick_interval` | ticks | `20` | How often `tick_action` runs |
| `cast_block_action` / `end_block_action` | block action | none | Once at the centre when it's cast / when it ends |
| `cast_entity_action` / `end_entity_action` | entity action | none | Once on the owner when it's cast / when it ends |

- A field ends when its time is up, when it's removed, when `max_count` pushes it out, and when its owner dies,
  logs out or changes dimension. Everyone inside then leaves (`leaving_action`), then the end actions run.
- **Logging out inside** counts as leaving (the leaving action runs before the player is saved, so a buff given on
  entry and taken on leaving never gets stuck); logging back in while inside counts as entering again.
- **Cost:** a field without `entry_action` / `leaving_action` doesn't watch who comes and goes; it only searches its
  area when `field_action` runs. At most 512 fields exist at once on a server; past that new casts are refused.
- Fields are not saved: a server restart removes them.
- Positions are exact (the entity's feet), not rounded to whole blocks like `area_of_effect`, so entering and
  leaving happen right at the edge.
- Block actions run at the centre block with the owner as their actor (for example `apoli:execute_command` with a
  `particle` command).

```json
{
  "type": "apoli:active_self",
  "key": { "key": "key.origins.primary_active" },
  "cooldown": 300,
  "entity_action": {
    "type": "fulkor_lib:cast_field",
    "id": "my_pack:healing_circle",
    "category": "buffing",
    "max_count": 1,
    "shape": "cylinder", "radius": [4, 1.5, 4],
    "duration": 240,
    "field_action": { "type": "apoli:target_action", "action": { "type": "fulkor_lib:genshin_heal", "amount": 2 } },
    "entry_action": { "type": "apoli:target_action", "action": {
      "type": "fulkor_lib:modify_attribute", "attribute": "atk", "amount": 0.2, "operation": "percent",
      "mode": "add", "id": "my_pack:circle_atk" } },
    "leaving_action": { "type": "apoli:target_action", "action": {
      "type": "fulkor_lib:modify_attribute", "attribute": "atk", "mode": "remove", "id": "my_pack:circle_atk" } },
    "tick_action": { "type": "apoli:execute_command",
      "command": "particle minecraft:happy_villager ~0.5 ~0.2 ~0.5 2 0.1 2 0 20" }
  }
}
```
A healing circle: heals everyone inside every second, +20% ATK while inside (taken away on leaving), green sparkles,
4 s per cast, only one at a time.

### Who owns a field, and the bow's impact marker

The owner matters: it is the actor of every bi-entity action of the field (so `genshin_damage` in it is the
owner's hit, with the owner's stats, reactions and kill credit), `remove_field` / `field_owner` / `max_count` count
the field as the owner's, and the field ends when its owner dies, logs out or changes dimension.

That's why `owner` exists. In `fulkor_lib:action_on_event`, the `bientity_action`'s actor is the event's sender
and its target the power's holder. For `fulkor_lib:bow_charged_impact` the sender is the impact marker: an
invisible marker entity at the landing spot that disappears after 10 s (section 23). A plain `cast_field` there would
be owned by the marker: it would end when the marker goes, and its hits would come from the marker, not from you. So:

- `"owner": "target"`: you (the holder) own it;
- `"on": "self"`: it goes on the actor, the marker, so at the landing spot.

Fields themselves need no marker: their actions run between real entities (the owner and whoever is inside), and the
centre only gets block actions, which need just a position. The one thing a field can't do is run an *entity*
action at its centre (an `area_of_effect` from the middle, a `play_effect` anchored there); use `field_action` on the
entities inside, block actions (commands, particles, sounds) at the centre, or the impact marker for bow shots.

### Field examples

**A delayed explosion where a charged shot lands** (2 s later, Cryo, everyone within 3 blocks except you and your
party, as your own hit):
```json
{
  "type": "fulkor_lib:action_on_event",
  "event": "fulkor_lib:bow_charged_impact",
  "bientity_action": {
    "type": "fulkor_lib:cast_field",
    "owner": "target",
    "on": "self",
    "radius": 3,
    "duration": 40,
    "ticks": 40,
    "include_owner": false,
    "bientity_condition": { "type": "fulkor_lib:same_party", "inverted": true },
    "field_action": { "type": "fulkor_lib:genshin_damage", "element": "cryo", "amount": 4, "gauge": 2 },
    "tick_action": { "type": "apoli:execute_command",
      "command": "particle minecraft:snowflake ~0.5 ~0.3 ~0.5 1.5 0.2 1.5 0.01 25 force" },
    "tick_interval": 10,
    "end_block_action": { "type": "apoli:execute_command",
      "command": "particle minecraft:explosion_emitter ~0.5 ~0.5 ~0.5 0 0 0 0 1 force" }
  }
}
```
How the timing works: `field_action` first runs `ticks` (40) after casting, and the field lasts 40 ticks, so it hits
exactly once, at 2 s, on whoever is inside then. `field_action` is the bi-entity `genshin_damage` itself (actor = you,
target = each one inside): don't wrap it in `apoli:target_action`, that would make each target hit itself.

**A ring of fire** (hollow: safe in the middle, burning on the edge):
```json
{
  "type": "fulkor_lib:cast_field",
  "shape": "cylinder_hollow", "radius": [6, 2, 6], "hollow_thickness": 1.5,
  "duration": 200, "ticks": 10, "include_owner": false,
  "field_action": { "type": "fulkor_lib:genshin_damage", "element": "pyro", "amount": 1 },
  "tick_action": { "type": "apoli:execute_command",
    "command": "particle minecraft:flame ~0.5 ~0.2 ~0.5 5 0.1 5 0 60 force" }
}
```

**A slowing swamp** (slow while inside; overlapping swamps slow once and the slow stays until you leave the last):
```json
{
  "type": "fulkor_lib:cast_field",
  "id": "my_pack:swamp", "category": "debuffing",
  "shape": "cylinder", "radius": [5, 1.5, 5], "duration": 300, "include_owner": false,
  "stack_entry_leaving": true,
  "entry_action": { "type": "apoli:target_action", "action": {
    "type": "fulkor_lib:modify_attribute", "attribute": "minecraft:movement_speed", "mode": "add",
    "amount": -0.4, "operation": "multiply_total", "id": "my_pack:swamp_slow" } },
  "leaving_action": { "type": "apoli:target_action", "action": {
    "type": "fulkor_lib:modify_attribute", "attribute": "minecraft:movement_speed", "mode": "remove",
    "id": "my_pack:swamp_slow" } }
}
```

**A turret spot** (zaps only the nearest enemy every second):
```json
{
  "type": "fulkor_lib:cast_field",
  "radius": 8, "duration": 400, "include_owner": false,
  "max_targets": 1, "targeting": "nearest",
  "target_condition": { "type": "apoli:entity_group", "group": "undead" },
  "field_action": { "type": "fulkor_lib:genshin_damage", "element": "electro", "amount": 2 }
}
```

**A cleanse** (removes the debuffing fields of everyone within 8 blocks; `remove_field` removes fields OWNED by the
entity it runs on, so run it on the casters):
```json
{
  "type": "apoli:area_of_effect",
  "radius": 8,
  "bientity_action": { "type": "fulkor_lib:remove_field", "category": "debuffing", "amount": 0 }
}
```

**A bonus only inside your own buffing field** (condition `in_field`; add `"id"` to only count one kind):
```json
{
  "type": "apoli:modify_damage_dealt",
  "condition": { "type": "fulkor_lib:in_field", "category": "buffing" },
  "modifier": { "operation": "multiply_base_multiplicative", "amount": 0.15 }
}
```

**A skill that only works while your field is out** (condition `field_owner`): put
`{ "type": "fulkor_lib:field_owner", "id": "my_pack:swamp" }` as the active power's `condition`.

### Action `fulkor_lib:remove_field` (entity and bi-entity)

Removes fields owned by the entity it runs on (bi-entity: the target; `"on": "self"` = the actor's).

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | string | none | Only fields with this id |
| `category` / `categories` | string / list | none | Only fields with one of these categories. With `id` too: both must match |
| `removal_order` | `oldest`, `newest` | `oldest` | Which go first |
| `amount` | integer | `1` | How many. `0` = all of them |
| `on` | `self` (or `actor`), `target` | `target` | Bi-entity: whose fields |

Without `id` and category it takes the id of that entity's most recent field and removes fields with that id (fields
without an id are one group). Example, a cleanse: `{ "type": "fulkor_lib:remove_field", "category": "debuffing",
"amount": 0 }`.

### Conditions `fulkor_lib:in_field` and `fulkor_lib:field_owner`

| Condition | Kind | True when |
|---|---|---|
| `fulkor_lib:in_field` | entity | the entity stands in a field |
| `fulkor_lib:in_field` | bi-entity | actor and target stand in the SAME field |
| `fulkor_lib:field_owner` | entity | the entity owns a live field |

All three take optional `id` and `category` / `categories` filters (no filter = any field). They check positions
(shape) only, not the field's target conditions. Example: `{ "type": "fulkor_lib:in_field", "category": "buffing" }`.

### Command

`/fulkor_lib field list` (op): every live field with its owner, id, categories, shape, centre, time and who is
inside.
