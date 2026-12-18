# Parties and questlines

## 21. Parties

Groups of players that everyone in them shares, saved with the world (they survive logouts and restarts). Made for
Genshin co-op but usable by any origin. A player is in one party at a time.

**Party types.** Every party has a type, and types never mix: a player can only join a party of the type their
`party_info` power names. Two ship with the mod:

| Type | Size |
|---|---|
| `genshin` | 4 players |
| `basic` | the creator's `party_size` (2 to 10) |

### The power `fulkor_lib:party_info`
Decides which party system a player uses. Without it they can't create a party, be invited or accept (leaving and
listing still work).
```json
{ "type": "fulkor_lib:party_info", "party_type": "genshin" }
```
```json
{ "type": "fulkor_lib:party_info", "party_type": "basic", "party_size": 6 }
```

| Field | Type | Default | Description |
|---|---|---|---|
| `party_type` | type id, required | | `genshin`, `basic`, or your own type (`my_pack:raid`, below). (It's not called `type`: Apoli uses `type` for the power type.) |
| `party_size` | 2 to 64 | the type's size | Only for types with `custom_size` (like `basic`): the size of a party this player creates. Joining someone else's party uses that party's size. |

### Commands (anyone, about their own party)

| Command | What it does |
|---|---|
| `/fulkor_lib party create` | A new party of your `party_info` type and size; you lead it |
| `/fulkor_lib party invite <player>` | Leader only. They need a `party_info` of the same type and no party. They get a clickable [Accept] |
| `/fulkor_lib party accept` | Joins the party of your latest invite (older invites are forgotten) |
| `/fulkor_lib party leave` | Leaves; if the leader leaves, the party is disbanded |
| `/fulkor_lib party kick <name>` | Leader only (works on offline members too) |
| `/fulkor_lib party list` | Members, who leads, each one's origin (or "no origin" / "offline") |
| `/fulkor_lib party edit ally_pvp <true\|false>` | Leader only. `false` (the default) = members can't hurt each other |
| `/fulkor_lib party force_leave <player>` | Ops only: takes a player out of their party (disbands it if they led it) |

**Ally PvP off** cancels any hit from a party member on another member, as if it never happened (no damage, no
knockback): melee, arrows and other projectiles, `genshin_damage`, reactions they cause, and Apoli damage that comes
from them. Damage with no attacker (lava, fall, a `damage` action without a source entity) can't be told apart and
still hurts.

### Apoli: action, conditions, events
**Entity action `fulkor_lib:action_on_party`**: runs a bi-entity action from you (actor) on every online member
(target).
```json
{
  "type": "fulkor_lib:action_on_party",
  "leader_only": false,
  "include_self": true,
  "bientity_action": { "type": "apoli:target_action", "action": { "type": "apoli:heal", "amount": 4 } }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `bientity_action` | bi-entity action, required | | actor = you, target = each member |
| `leader_only` | boolean | `false` | Only does anything if you're the party leader |
| `include_self` | boolean | `true` | `false` = everyone but you |

**Condition `fulkor_lib:in_party`** (entity): you're in a party; `"party_type": "genshin"` (optional) = a party
of that type.
```json
{ "type": "fulkor_lib:in_party" }
```
**Condition `fulkor_lib:same_party`** (bi-entity): the actor and the target are in the same party (only buff
allies, never hit allies...); optional `party_type` too.
```json
{ "type": "fulkor_lib:same_party" }
```
**Condition `fulkor_lib:party_size`** (entity): how many members your party has (0 if none), with `comparison`
(default `>=`) and `compare_to`.
```json
{ "type": "fulkor_lib:party_size", "comparison": "==", "compare_to": 4 }
```
**Conditions `fulkor_lib:origin_in_party` and `fulkor_lib:power_in_party`** (entity): someone in your party has
that origin / that power. For team-up powers ("+20% DMG while a Pyro character is in the party").
```json
{ "type": "fulkor_lib:origin_in_party", "origin": "my_pack:bennett" }
```
```json
{ "type": "fulkor_lib:power_in_party", "power": "my_pack:raiden/burst", "all": true, "include_self": true }
```

| Field | Type | Default | Description |
|---|---|---|---|
| `origin` / `power` | id, required | | The origin (any layer) / the Apoli power to look for |
| `all` | boolean | `false` | `false` = one member having it is enough; `true` = every counted member must (and there must be at least one) |
| `include_self` | boolean | `false` | Count yourself too. Without a party, only you can count (so `false` = never true) |
| `online_only` | boolean | `false` | `false` = every member counts, offline ones with what they had when last seen online (remembered and saved); `true` = only online members count |

Lag-safe on its own: at most 10 members are checked, and each answer is remembered and reused until the party
changes (join, leave, kick, disband), someone joins or leaves the server, you respawn or rejoin, or 10 seconds
pass (origins and powers can change without the party changing). What each member has is remembered when they join a
party, join the server, log out and whenever they're checked, so offline members can still count.

**Events** for `fulkor_lib:action_on_event`: `fulkor_lib:party_join` (to every online member, sender = who joined;
also to the creator on create) and `fulkor_lib:party_leave` (to the members, sender = who left / was kicked; on a
disband to everyone).

Party conditions only know the answer on the server (on the client they're false).

### Your own party types
`data/<namespace>/fulkor_lib/party_type/<name>.json` makes a new type `<namespace>:<name>` (players use it with
`"party_type": "<namespace>:<name>"`). It can't mix with any other type.
```json
{ "max_size": 8, "custom_size": false, "domains": false }
```

| Field | Default | Description |
|---|---|---|
| `max_size` | `4` | The party size (2 to 64); with `custom_size`, the most `party_size` may ask for |
| `custom_size` | `false` | The creator's `party_size` decides the size (2 to `max_size`) |
| `domains` | `false` | Players of this type may start domains (non-ops), and its parties go in together. `genshin` has it on |

The built-in ones are files too (`data/fulkor_lib/fulkor_lib/party_type/genshin.json`, `basic.json`), so a datapack
can override them.

---

## 22. Questlines

A personal quest line for an origin, all in one power. No scoreboards or functions: the mod saves each player's
progress (it survives deaths, logouts and restarts). Progress only moves through the `fulkor_lib:quest_progress`
action, so anything can push it: an `action_on_ability`, an Apoli `action_on_kill`, an item use, an event...

### The power `fulkor_lib:questline`
```json
{
  "type": "fulkor_lib:questline",
  "name": "Path of the Shogun",
  "ordered": true,
  "condition": { "type": "fulkor_lib:in_domain", "inverted": true },
  "action": { "type": "apoli:execute_command", "command": "title @s title \"Questline complete!\"" },
  "quests": [
    {
      "id": "training",
      "name": "Training",
      "ordered": true,
      "action": { "type": "apoli:execute_command", "command": "say Training done" },
      "progress": [
        { "id": "skill_uses", "name": "Use your Elemental Skill", "max": 3 },
        { "id": "slimes", "name": "Defeat slimes", "max": 10,
          "condition": { "type": "apoli:daytime" },
          "action": { "type": "apoli:execute_command", "command": "say 10 slimes!" } }
      ]
    },
    {
      "id": "mastery",
      "name": "Mastery",
      "progress": [ { "id": "bursts", "name": "Use your Elemental Burst", "max": 2 } ]
    }
  ]
}
```
**The line** (the power itself):

| Field | Type | Default | Description |
|---|---|---|---|
| `quests` | list (1 to 20), required | | The quests |
| `ordered` | boolean | `true` | `true` = a quest can only progress once every quest before it is complete |
| `condition` | entity condition | none | Apoli's own power condition: while it's false, nothing in this questline can change |
| `action` | entity action | none | Runs when the last quest is completed |
| `name` | string | none | For your own reference |

**A quest:**

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | string, required | | Unique in the questline; the progress is saved under it (so you can reorder quests later) |
| `progress` | list (1 to 10), required | | Its progress entries |
| `ordered` | boolean | `true` | `true` = a progress can only go up once every progress before it (in this quest) is full |
| `condition` | entity condition | none | While false, this quest can't change |
| `action` | entity action | none | Runs when its last progress becomes full (the quest is complete when all are full) |
| `name` | string | none | For your own reference |

**A progress:**

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | string, required | | Unique in its quest |
| `max` | 1 to 9999 | `1` | How much it holds; full = complete |
| `condition` | entity condition | none | While false, this progress can't change |
| `action` | entity action | none | Runs when it becomes full |
| `name` | string | none | For your own reference |

Progress stays between 0 and `max`. Going down is always allowed (ordering only stops going up). Actions run each
time something *becomes* full or complete, so lowering it and filling it again runs the action again.

### Action `fulkor_lib:quest_progress` (entity)
Adds to (or sets) one or more progress entries of one quest.
```json
{
  "type": "fulkor_lib:quest_progress",
  "questline": "my_pack:raiden/questline",
  "quest": "training",
  "progress": [
    { "id": "skill_uses" },
    { "id": "slimes", "amount": 2 },
    { "id": "other", "amount": -1 },
    { "id": "another", "set": 5 }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `questline` | power id, required | The questline power (the holder must have it, active) |
| `quest` | string, required | The quest's id |
| `progress` | list (1 to 10), required | Each: `id`, and `amount` (default `1`; negative lowers it) or `set` (sets it). Numbers or Apoli expressions |

The entries are applied in order, so in an ordered quest one action can fill the first progress and then move the
second. There's no "complete" action: adding the full amount completes it.

### Action `fulkor_lib:reset_questline` (entity)
Puts progress back to 0 (no actions run).
```json
{ "type": "fulkor_lib:reset_questline", "questline": "my_pack:raiden/questline" }
```
```json
{ "type": "fulkor_lib:reset_questline", "questline": "my_pack:raiden/questline", "quest": "training", "progress": ["slimes"] }
```

| Field | Type | Description |
|---|---|---|
| `questline` | power id or a list, required | Only this: everything in it (them) is reset |
| `quest` | string | Only this quest |
| `progress` | list of ids | Only these progress entries of `quest` (needs `quest`) |

### Condition `fulkor_lib:quest_progress` (entity)
Without `progress`: is the quest complete? With `progress`: does each listed progress pass its comparison? All
must pass. Invert it (`"inverted": true`) for "not completed". Server side only (false on the client).
```json
{ "type": "fulkor_lib:quest_progress", "questline": "my_pack:raiden/questline", "quest": "training" }
```
```json
{
  "type": "fulkor_lib:quest_progress",
  "questline": "my_pack:raiden/questline",
  "quest": "training",
  "progress": [ { "id": "slimes", "comparison": ">=", "compare_to": 5 }, { "id": "skill_uses", "compare_to": 3 } ]
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `questline` | power id, required | | |
| `quest` | string, required | | |
| `progress` | list | none | Each: `id`, `comparison` (default `>=`), `compare_to` |

### Example: counting kills
Apoli's `action_on_kill` pushes the progress (here: only slimes count):
```json
{
  "type": "apoli:action_on_kill",
  "target_condition": { "type": "apoli:entity_type", "entity_type": "minecraft:slime" },
  "entity_action": { "type": "fulkor_lib:quest_progress", "questline": "my_pack:raiden/questline",
                     "quest": "training", "progress": [ { "id": "slimes" } ] }
}
```

---
