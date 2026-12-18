# Hunts, lifesteal and memosprites

## 24. Hunts and lifesteal

### Hunts: `fulkor_lib:hunt`
Marks a target and shows a trail from the hunter to it, like a blood trail you can follow. The trail follows a real
walking path (around walls, through doors, up stairs) along the ground and updates as both move. It's drawn as a
drifting, windy dust in one color, flowing from the hunter toward the target.

**Bi-entity action** `fulkor_lib:hunt`: the actor hunts the target. Using it again on the same target replaces the
settings and restarts the duration.
```json
{
  "type": "fulkor_lib:hunt",
  "duration": 600,
  "max_range": 48,
  "update_ticks": 10,
  "draw_distance": 24,
  "color": "#8E1B1B",
  "spacing": 0.35,
  "height": 0.15,
  "visible_to": "hunter"
}
```

| Field | Default | Description |
|---|---|---|
| `permanent` | `false` | Never times out (it still ends for the reasons below). `duration` is ignored then. |
| `duration` | `200` | Ticks before it ends (600 = 30 s). |
| `max_range` | `48` | Farther apart than this (or in different dimensions): the trail hides until they're in range again. |
| `update_ticks` | `10` | How often the path is recalculated. |
| `draw_distance` | `24` | How many blocks of trail are drawn from the hunter (0 = all the way to the target). |
| `color` | `#8E1B1B` | `"#RRGGBB"`: the dust's color (it fades to a darker shade). |
| `spacing` | `0.35` | Blocks between dust points along the trail. |
| `height` | `0.15` | How far above the ground it floats. |
| `visible_to` | `hunter` | Who sees it: `hunter`, `target`, `both`, `party` (the hunter and their party), `all` (everyone in the dimension). |
| `fallback` | `line` | No walkable path (the target flies, is across water...): `line` = a straight line to it, `none` = no trail. |

A hunt ends when its duration runs out, with `fulkor_lib:remove_hunt`, or when either one logs out, dies, is removed
or unloaded. Hunts aren't saved (a restart clears them). Out of range costs nothing: no path is searched until
they're back in range. A path search is the same work one mob chasing a player does, about twice a second.

**Several hunts at once:**

- A hunter can hunt up to 10 targets at once. Each hunt is separate: its own trail, its own settings and its own
  duration; each one ends on its own. Hunting the same target again replaces that hunt's settings and restarts it.
- A target can be hunted by up to 5 hunters at once. Each hunter gets their own trail to it (whoever `visible_to`
  allows sees each one; with `target` / `both`, the hunted player sees one trail per hunter, each starting at that
  hunter).
- Past those limits a new hunt is simply ignored (no error); hunting a target you already hunt still works. The
  limits are fixed.
- With no hunts, nothing happens: `remove_hunt` simply does nothing and `fulkor_lib:hunted` is false.
- Every active, in-range hunt searches its own path; the limits keep that small.

**Removing:** `fulkor_lib:remove_hunt`

- Entity action: `{ "type": "fulkor_lib:remove_hunt", "role": "hunter" }` ends the entity's hunts. `role`: `hunter`
  (default: the ones it started), `target` (the ones on it), `both`.
- Bi-entity action: `{ "type": "fulkor_lib:remove_hunt" }` ends the actor's hunt on the target.

**Condition** `fulkor_lib:hunted`

- Bi-entity: the actor is hunting the target. `{ "type": "fulkor_lib:hunted" }`
- Entity: `{ "type": "fulkor_lib:hunted", "role": "target" }`: someone hunts this entity (`target`, default), it hunts
  someone (`hunter`), or either (`both`).

Example, mark what you look at for 30 s:
```json
{
  "type": "apoli:active_self",
  "key": "key.apoli.primary_active",
  "cooldown": 60,
  "entity_action": {
    "type": "apoli:raycast", "distance": 32, "radius": 0.5,
    "bientity_action": { "type": "fulkor_lib:hunt", "duration": 600 }
  }
}
```
Bonus damage on hunted targets: an `apoli:action_on_hit` (or `modify_damage_dealt`) with
`"bientity_condition": { "type": "fulkor_lib:hunted" }`.

### Lifesteal: `fulkor_lib:lifesteal`
A power that heals the holder from the damage they really dealt: the health (and absorption) the target actually
lost, after armor, Protection, resistance and shields, never counting overkill. Apoli's own `damage` value in
`action_on_hit` is the hit before all that, so it overheals against armored or nearly dead targets.
```json
{
  "type": "fulkor_lib:lifesteal",
  "percent": 0.2,
  "max_per_hit": 4,
  "damage_condition": { "type": "apoli:amount", "comparison": ">=", "compare_to": 2 },
  "bientity_condition": { "type": "fulkor_lib:hunted" },
  "target_condition": { "type": "apoli:entity_group", "group": "undead", "inverted": true },
  "categories": [],
  "elements": [],
  "cooldown": 0,
  "healing_bonus": true,
  "negative_as_damage": false
}
```

| Field | Default | Description |
|---|---|---|
| `percent` | (required) | Share of the damage dealt that heals you (0.2 = 20%). Negative = you lose that share instead (-0.5 = every hit costs you half the damage you dealt): health taken directly, ignoring armor, shields and invulnerability frames, and it can kill you (never in creative or spectator). |
| `max_per_hit` | none | The most one hit can heal (or take, when negative). |
| `damage_condition` | none | An Apoli damage condition, like on `modify_damage_dealt`. Its `amount` is the damage really dealt. Only projectiles: `{ "type": "apoli:in_tag", "tag": "#minecraft:is_projectile" }`. |
| `bientity_condition` | none | Actor = you, target = the one hit. |
| `target_condition` | none | Checked on the one hit. |
| `categories` | all | Only these Genshin categories: `normal_attack` (every melee hit is one), `charged_attack`, `plunging_attack`, `skill`, `burst`, `none`. |
| `elements` | all | Only hits of these elements: `pyro` ... `dendro`, or `physical` (non-elemental hits, vanilla ones included). |
| `cooldown` | `0` | Ticks between heals. |
| `healing_bonus` | `true` | Your Healing Bonus multiplies the heal (like `genshin_heal`), and it counts as healing for `action_when_healed` / `action_on_healing`. Not used for negative lifesteal. |
| `negative_as_damage` | `false` | With a negative `percent`: `true` makes it a real hit on you (damage type `fulkor_lib:lifesteal`): armor, Protection, shields and invulnerability frames apply, you flinch, `action_when_hit` fires, and it has its own death message ("... was drained by their own lifesteal"). It counts as dealt by the one you hit. `false` = a plain health drain. |

The conditions can't tell Genshin categories or elements apart, so those keep their own fields.

Negative lifesteal is a plain health drain by default, like a negative `apoli:heal`: your health is simply lowered
(no hurt animation, knockback, armor, shields or `action_when_hit`), and at 0 you die ("... died"). With
`negative_as_damage` it's a real hit instead. A real hit can be blocked by invulnerability frames: if you were
just hit, part or all of it may not land.
Several lifesteal powers stack (each heals on its own). Use the power's `condition` to turn it on and off.

---

## 25. Memosprites

A memosprite is a summoned helper with a body of its own: a mob that fights, buffs, heals, or just stands
somewhere (a turret, a flag, a mirror, a marker). Whoever summons it is its memomaster. A memosprite is made of
two data files (its info file and the powers it uses) plus, if you want it visible, a model.

### The rules

- **Up to 3 at once** per memomaster. A 4th pushes out the oldest (reason `replaced`).
- **Summoning one that's already out** (same id) resummons it: a fresh copy in the same spot, back to its
  original state (full health, full duration, none of its buffs), and its `on_resummon` slot is used. It isn't a
  dismiss, and it keeps its place in the order.
- **Stats are shared, live.** It takes its memomaster's final Genshin stats part by part: their base becomes its
  base, their % bonus its % bonus, their flat bonus its flat bonus, times `stat_transfer`. The copy is refreshed on
  summon / resummon, every 5 seconds, and right before it uses a slot. Its own buffs (`modify_attribute`, effects...) stack
  on top as usual.
- **Health:** `base_hearts`, plus the hearts its copied HP stat gives (every full 5 HP = half a heart, as for
  players), depending on `hp_hearts`.
- **The hit is the memosprite's, the kill is the memomaster's.** Its damage uses its own (copied) stats, and it is
  the attacker for reactions, lifesteal, events and for the mob it hits (which gets angry at the memosprite). A
  kill counts for a player memomaster: the mob drops its player-kill loot and XP, and kill statistics and
  advancements go to them.
- **Element:** a memosprite without its own `fulkor_lib:genshin_info` power uses its memomaster's, so
  `genshin_damage` without an `element` uses the memomaster's element. Give it its own `genshin_info` (in a slot)
  for a different element.
- **Sides:** a `friendly` memosprite never hurts its memomaster, their party members, or their (and their party's)
  memosprites. That side can't hurt it either (so your sweeps don't kill your own turret). Self-damage always
  works.
- **When the memomaster dies**, all their memosprites end (`memomaster_died`), persistent or not.
- **Logout and restart:**
  - Not `persistent`: it ends when the memomaster logs out (`memomaster_left`) and is never kept across a restart.
  - `persistent`: one that moves goes away with the memomaster on logout and comes back next to them when they
    join; a `stationary` one stays where it is. Both survive restarts.
- **Dimensions:** `follow` and `free` memosprites go with their memomaster into any dimension; `stationary` ones
  stay.
- A non-persistent memosprite left so far away that its area unloads ends (`unloaded`). If its info file is gone
  after a `/reload`, it ends (`dismissed`).
- A memosprite never drowns, suffocates or takes fall damage, never despawns, and drops nothing.
- At most 256 memosprites are loaded on a server at once; summons past that are refused.

### The info file: `data/<ns>/fulkor_lib/memosprite/<name>.json`
Its id is `<ns>:<name>`. Every field is optional.
```json
{
  "movement": "stationary",
  "targetable": true,
  "invulnerable": false,
  "persistent": false,
  "friendly": true,
  "target_friendly_mobs": false,
  "targeting": "manual",
  "skill_casting": "manual",
  "hp_hearts": "always",
  "stat_transfer": 100,
  "duration": 600,
  "base_hearts": 5,
  "base_armor": 4,
  "base_movement_speed": 0.25,
  "width": 0.9,
  "height": 1.2,
  "skill_1": "my_pack:memosprite/turret/shot",
  "on_summon": "my_pack:memosprite/turret/summon_flash",
  "on_target": ["my_pack:memosprite/turret/lock_on"],
  "general_power": "my_pack:memosprite/turret/passives",
  "ai": { "sight_range": 12 },
  "skill_ai": { "skill_1": { "kind": "damage", "targets": "enemy", "range": 10 } },
  "hud": { "icon": "my_pack:memosprite/turret" }
}
```
**Switches**

| Field | Default | Description |
|---|---|---|
| `targetable` | `true` | `false` = mobs never pick it as a target (it can still be hit, e.g. by area damage). |
| `invulnerable` | `false` | It can be hit but takes no damage (`/kill` still works). |
| `persistent` | `false` | Survives logout and restart (see the rules above). |
| `friendly` | `true` | Never hurts its memomaster's side (see the rules above). |
| `target_friendly_mobs` | `false` | Its automatic targeting may also pick passive mobs (cows, villagers...). |
| `dismiss_on_swap` | `false` | Teams (experimental, section 26): dismissed (reason `swapped_out`) when the character that summoned it is swapped out. |

**Choices**

| Field | Default | Values |
|---|---|---|
| `movement` | `follow` | `stationary` (stays where it was placed, can't be pushed), `follow` (stays near its memomaster), `free` (moves on its own around its memomaster). |
| `targeting` | `auto` | `auto` (finds its own targets, see the AI) or `manual` (only what `target_memosprite` points it at). |
| `skill_casting` | `auto` | `auto` (uses its skills with `skill_ai` hints by itself), `manual` (only when asked with `cast_memosprite_skill`), `mixed` (only the skill slots in `auto_skills` by itself). |
| `auto_skills` | none | With `mixed`: the skill slots it uses by itself, e.g. `["skill_1"]`. |
| `hp_hearts` | `always` | How its copied HP stat turns into hearts: `always` (follows the memomaster's HP live), `on_summon` (set on summon / resummon only), `none` (never: only `base_hearts`). |

**Body**

| Field | Default | Description |
|---|---|---|
| `stat_transfer` | `100` | 0 to 1000: % of the memomaster's stats it gets (one number for every stat; 50 = half). |
| `duration` | none | Ticks (1 or more) until it ends (`timeout`). None = until something else ends it. |
| `base_hearts` | `10` | 0.5 to 1024: its own hearts (10 = 20 health), before the hearts from HP. |
| `base_armor` | `0` | 0 to 30: its armor. |
| `base_movement_speed` | `0.25` | 0 to 2: its walking speed (a zombie is 0.23, a player about 0.1 in these units). |
| `width`, `height` | `0.6`, `1.8` | 0.1 to 8 each: its hitbox in blocks (a model doesn't set it). |
| `ai` | | Its AI's settings (see [The AI](#the-ai-ai)). |
| `skill_ai` | none | How its AI uses each skill slot (see [Skill hints](#skill-hints-skill_ai)). |
| `model` | its own id | Use another memosprite's look: `"model": "my_pack:big_turret"`. |
| `hud` | | Its circle on the memomaster's HUD: `icon`, `inverted`, `bars` (see [Its HUD circle](#its-hud-circle-hud)). |
| `ride` | none | It can be ridden (see [Riding it](#riding-it-ride)). |

### The slots
`skill_1`, `skill_2`, `skill_3`, `on_summon`, `on_resummon`, `on_target` and `general_power` each take one Apoli
power id or a list (normal power files under `data/<ns>/powers/`). The memosprite has every power of every slot
while it's out (granted with the source `fulkor_lib:memosprite`, checked again every 5 seconds so `/reload` changes
apply). The slots are groups, not limits: any power can go in any slot, but usually:

- `skill_1` / `skill_2` / `skill_3`: its abilities, as active powers (`apoli:active_self`, ...). It uses them when
  asked (`cast_memosprite_skill`) or by itself (`skill_casting` + `skill_ai`).
- `on_summon`, `on_resummon`, `on_target`: active powers used at that moment (on target = whenever it gets a new
  target).
- `general_power`: passives it simply has (an aura that buffs allies, its own `genshin_info`...).

**Using a slot** presses every power in it the way its key would: each power's own `condition` and cooldown decide
whether it fires. The stats are copied first. If at least one power fired, the slot counts as used: its animation
plays and `memosprite_skill_use` is sent. Powers that can't be pressed (a resource, a passive) are just held;
pressing skips them, so a skill can keep its own charges in the same slot.

Keeping a memosprite's powers in their own folder (`data/<ns>/powers/memosprite/<name>/`) is tidy, but any power id
works, and several memosprites can share a power.

### The AI: `ai`
The AI moves the memosprite, picks its targets (with `targeting: auto`) and uses its skills (with `skill_casting`
`auto` / `mixed`, using the hints in `skill_ai`). Only `fulkor_lib:default` exists so far.
```json
"ai": {
  "type": "fulkor_lib:default",
  "sight_range": 16,
  "max_chase": 12,
  "line_of_sight": "both",
  "enemy_pick": "nearest",
  "follow_distance": 3,
  "wander_distance": 6,
  "teleport_distance": 24
}
```

| Field | Default | Description |
|---|---|---|
| `type` | `fulkor_lib:default` | Which AI drives it. |
| `sight_range` | `16` | 1 to 64 blocks, measured from the memosprite (not its memomaster). It never sees or uses anything farther away, whatever the skill's range: sight 8 with a range 12 skill = the skill reaches 8. A target that gets farther than this is dropped. |
| `max_chase` | `12` | 0 to 256 blocks it may walk while chasing one target, counted from where that chase started. Past it, it gives up and comes back. |
| `line_of_sight` | `both` | Which targets it must really see (no walls in between) to pick them: `enemy`, `ally`, `both` or `none`. With `enemy` / `both`, a target that stays out of view for 2 seconds is dropped. |
| `enemy_pick` | `nearest` | How it picks among enemies when none has priority (see below): `nearest` (always the closest) or `spread` (a random one among those at most 3 blocks farther than the closest, so several memosprites split up instead of all hitting the same enemy). |
| `follow_distance` | `3` (`free`: `8`) | 0 to 64 blocks. Farther than this from its memomaster, it walks back to them. |
| `wander_distance` | `6` | 0 to 64 blocks, `free` only: how far around its memomaster it wanders. |
| `teleport_distance` | `24` | 2 to 256 blocks. Farther than this from its memomaster, it drops its target and teleports next to them. |

**Movement**

- `stationary`: never moves and never teleports, however far its memomaster goes. It only turns to face its target
  and uses skills on what is already in range.
- `follow`: stands still near its memomaster; once they are farther than `follow_distance` it walks after them, and
  past `teleport_distance` it teleports to them.
- `free`: like `follow` (with a default `follow_distance` of 8), but when it has caught up it idles a few seconds,
  then wanders to a random spot up to `wander_distance` around its memomaster, idles again, and so on.
- `follow` and `free` go along into other dimensions.

**Finding targets** (`targeting: auto`)

- It looks around every 2 seconds, and right away when its memomaster deals damage, its memomaster takes damage, or
  it takes damage itself (each of these at most once every 2 seconds). It also looks again right away when it loses
  its target (it died, can't be hurt any more, went out of sight, or the chase was given up).
- It only looks for enemies when one of its enemy skills (`skill_ai` with `enemy` in `targets`) is ready to be used.
  A memosprite with no `skill_ai` at all still picks the nearest enemy, so `on_target` and `at_memosprite_target`
  work for it.
- **Priority:** first what its memomaster hit, then what hit its memomaster, then what hit the memosprite (each for
  15 seconds after the hit), then the rest by `enemy_pick`. It switches to a higher-priority enemy when one shows up.
- **Who is an enemy:** never its own side (its memomaster, their party, and all their memosprites). Hostile mobs
  are. Anything that hit its memomaster or the memosprite is. Any mob (another memosprite too) that is going after
  its side is. Players only count for 30 seconds after a hit between them and the memomaster's side (the memomaster,
  their party members, or any of their memosprites). Passive mobs (cows, villagers...) only count with
  `target_friendly_mobs: true`. Nothing that can't be hurt counts: invulnerable entities (`Invulnerable:1b`) and
  players in creative or spectator mode. A target that becomes one of these mid-fight is dropped.

**Chasing**

- With a target, it walks toward it until it is within the shortest range of its enemy skills (a range 2 strike
  and a range 8 blast = it stays at 2). Heal and buff skills don't count here. With no enemy skill it doesn't walk to
  its target, it only faces it.
- Past `max_chase` from where the chase started, or after 5 seconds without getting any closer (something in the
  way), it gives up: it ignores that enemy for 5 seconds (or until that enemy hits someone or is hit again) and comes
  back to its memomaster.
- Out of `sight_range`, the target is dropped at once.

**With `targeting: manual`** it never picks targets itself: it only goes after what `target_memosprite` gives it.
Its auto skills are still used, aimed at that target only (no other enemies, whatever `count` says), and global
skills still follow `only_in_combat`.

### Skill hints: `skill_ai`
The AI can't read what a power does, so each skill slot it should use by itself gets hints. A skill slot without
hints is never used by the AI on its own (only `cast_memosprite_skill` can use it).
```json
"skill_ai": {
  "skill_1": { "kind": "damage", "targets": "enemy", "range": 2.5, "priority": 2 },
  "skill_2": { "kind": "damage", "targets": "enemy", "count": 3, "range": 10, "priority": 1 },
  "skill_3": {
    "kind": "heal", "targets": ["memomaster", "party"], "allies": "memomaster", "range": 8, "priority": 1,
    "target_condition": { "type": "apoli:relative_health", "comparison": "<", "compare_to": 0.8 }
  }
}
```

| Field | Default | Description |
|---|---|---|
| `kind` | `damage` | `damage`, `heal` or `buff`. Heals go to the ally with the lowest health share first; damage and buffs to the best enemy / the nearest ally. |
| `targets` | `enemy` | One or a list: `enemy`, `memomaster` (only its own memomaster), `party` (its memomaster's side: the memomaster, their party members and all their memosprites, itself included), `global` (no target needed: a self buff, breaking blocks around it, an area pulse...). |
| `allies` | both | For `party`: which allies count, one or both of `memomaster` (players and mobs that aren't memosprites) and `memosprite`. |
| `count` | `1` | 1 to 10: the most targets one use is aimed at (not a minimum). Ignored for `memomaster`. For `enemy` the first one is always its target; the rest are other enemies within `range`, nearest first. |
| `range` | `4` | 0.5 to 64 blocks. Never more than `sight_range`. |
| `priority` | `1` | Any whole number (negative too). Lower goes first. Skills with the same priority are tried in random order. |
| `target_condition` | none | An Apoli entity condition every possible target must pass (e.g. "below 80% health" for a heal). No target passes = the skill isn't used. |
| `only_in_combat` | `true` | For `buff` skills and `global` skills: `true` = only used by itself while an enemy is around (it has a target or sees an enemy); `false` = used whenever it is ready. |
| `cooldown` | `0` (off) | 0 to 72000 ticks. After using this slot, the AI waits this long before using it by itself again. See "Cooldown vs the power's own cooldown" below. |
| `duration` | `0` (off) | 0 to 72000 ticks. Every target of a use is marked for this long, and the AI won't aim this slot at a marked target by itself. It picks someone else, or moves on to its next skill when everyone is marked. Each slot has its own marks. |

**Cooldown vs the power's own cooldown.** The AI already waits for the powers' own cooldowns (step 1 below), so for
a power that has a cooldown, the `cooldown` hint does the same job, and the AI waits for whichever of the two is
longer. The hint matters for powers without a cooldown (or with a shorter one): it stops the AI from using them
every time it thinks. It only limits the AI: the power itself can still be used by anything else.

**Cooldown + duration together** keep a buff up on several allies in turn. Example: `"cooldown": 300, "duration":
605` with `count` 1. It buffs ally A at 0, ally B at 300 (A is still marked), waits at 600 (both marked), and buffs A
again at 605. For enemy skills the same marks spread a debuff: a marked target is skipped, and the other enemies in
`range` are tried instead (even with `count` 1).

Asked skills (`cast_memosprite_skill`) ignore `cooldown` and `duration`, but still start them: an asked buff marks its
targets like any other use. Both are forgotten when the memosprite is resummoned.

**How it uses its skills.** A few times a second it goes through its auto skills in `priority` order and uses the
first one that works, at most one per check:

1. The slot is skipped if none of its powers could fire right now: suppressed, its power `condition` is false, or on
   cooldown. (So a condition on the power itself, like "only while I'm below half health", is respected.) A slot
   that was pressed but did nothing waits 1 second before it is tried again.
2. `buff` / `global` skills are skipped out of combat (see `only_in_combat`).
3. It gathers possible targets: for `enemy` only its current target (no target, or the target failing
   `target_condition` = no enemies at all, so an enemy skill never hits anything before it has picked a target);
   with `count` above 1 and the target within `range`, the other enemies in range come after it, nearest first. For
   `memomaster` / `party` its allies (lowest health first for heals, else nearest). Each must be in sight, seen if
   `line_of_sight` says so, and pass `target_condition`.
4. Up to `count` of them that are within `range` become the skill's targets. None in range: it walks closer to the
   first one (an enemy through the chase above), and tries the next skill. `global` skills don't need any.
5. It turns to face the first target and uses the slot (see "Using a slot"). Its powers reach those targets with
   `fulkor_lib:at_memosprite_target`.

Which skills it uses by itself depends on `skill_casting`: `auto` = every slot with hints, `mixed` = only the slots
in `auto_skills` (that have hints), `manual` = none.

**Asked skills** (`cast_memosprite_skill`) go first and ignore `only_in_combat`. They follow the same steps, so a
skill that needs a target waits (walking closer if it has to) until one is in range, for up to 5 seconds; a
`global` skill is used as soon as it is ready. A slot without hints is aimed at its current target, if any.

### Its HUD circle: `hud`
Every memosprite its memomaster (a player) has out gets a circle on their screen, up to 3, in the order they were
summoned:

- The first sits closest to the middle of the screen, the second on the other side, the third on top.
- The player picks where the group goes in their own settings: above the hearts and hunger (default), left or right of
  the hotbar, or off, plus size and a nudge (see [Player options](commands.md#10-player-options)).
- **Inside:** its icon. Without an icon file the circle stays empty.
- **Left side, the life arc:**
  - **green** = its health, for a memosprite that can be hurt (even if it also has a `duration`);
  - **shields** go on top of the green health like the layers of a boss health bar: each shield is its own layer in
    its element's colour (gold for a shield without an element), filled by how much of its HP is left; the newest
    covers the older one, which covers the health. Example: Pyro then Anemo = the Anemo layer, under it Pyro, under
    it the green health.
  - **blue** = time left, for an `invulnerable` memosprite with a `duration`;
  - **none** if it has neither.
- **Right side, up to 3 gold cooldown arcs:** one per slot with a cooldown. The skill slots come first (`skill_1`,
  `skill_2`, `skill_3`); a skill slot without a cooldown power is skipped and the next slot with one takes its arc, in
  this order: `on_target`, `general_power`, `on_summon`, `on_resummon`. A slot's first cooldown power is the one
  shown. So a memosprite can have 0 to 3 gold arcs. They fill up while recovering (full = ready).
- **Greyed out:** a memosprite that is still out but too far away to be loaded (left in another area or dimension).
  Its arcs come back once it loads again.
- **Resource bars:** `bars` makes a slot's gold arc show one of the memosprite's own resources (a counter, a
  duration...) instead of a cooldown. The arc sits where that slot's arc goes and is filled as much as the resource
  is (min = empty, max = full); `inverted` turns it the other way. It shows as long as the memosprite has that
  resource power (give it through a slot, e.g. `general_power`); the slot doesn't need a cooldown power.

```json
"hud": { "icon": "my_pack:memosprite/turret", "inverted": false, "bars": { "skill_2": "my_pack:turret_charges" } }
```

| Field | Default | Description |
|---|---|---|
| `icon` | `<ns>:memosprite/<name>` | A texture under `textures/gui/` without `.png`: the default for `my_pack:turret` is `assets/my_pack/textures/gui/memosprite/turret.png`. Any size, no `.mcmeta` needed (always drawn smooth); it is drawn square in the circle, so round art with transparent corners looks best. 128x128 with anti-aliased edges: see [Clean edges on HUD pictures](hud.md#clean-edges-on-hud-pictures). Missing file = an empty circle. |
| `inverted` | `false` | `true` = the gold arcs drain instead (empty = ready), like Apoli's `hud_render` `"inverted"`. Resource bars turn the other way too. |
| `bars` | none | Slot name (`skill_1`, `skill_2`, `skill_3`, `on_target`, `general_power`, `on_summon`, `on_resummon`) -> the id of a resource power the memosprite holds. That slot's arc shows the resource instead of a cooldown. |

**Tutorial: give a memosprite its HUD circle**

Say your memosprite is `my_pack:turret` (the file `data/my_pack/fulkor_lib/memosprite/turret.json`).

1. **The circle itself needs nothing.** Every memosprite out gets one on its memomaster's screen. With nothing else
   set you get an empty circle, the life arc and the gold cooldown arcs.
2. **Draw the icon:** a square PNG, 128x128, transparent background, the turret round and in the middle, with
   anti-aliased edges (see [Clean edges on HUD pictures](hud.md#clean-edges-on-hud-pictures)). It is shown in full color,
   not tinted.
3. **Save it where the default looks** (no `hud` field needed):
   ```
   my_resource_pack/
     pack.mcmeta
     assets/my_pack/textures/gui/memosprite/turret.png
   ```
   Somewhere else, for example several memosprites sharing one picture: set `"hud": { "icon": "my_pack:icons/turret" }`
   = `assets/my_pack/textures/gui/icons/turret.png`.
4. **Turn the resource pack on** (or send it as the server's resource pack). Already on: press F3+T.
5. **Summon it** (`/fulkor_lib memosprite summon my_pack:turret @s`, or your summon power). The circle shows above
   your hearts and hunger, with the icon inside.
6. **Pick the arcs** (optional):
   - Life arc: green health if it can be hurt; blue time left if it is `invulnerable` with a `duration`.
   - Gold arcs: give slots cooldown powers (`skill_1` first). For a counter or a charge instead of a cooldown, add
     `"bars": { "skill_2": "my_pack:turret_charges" }`, a resource power the memosprite holds.
   - `"inverted": true` if you want the gold arcs to drain instead of fill.
7. **Players can move it:** each player picks top / left / right / off, size and offsets in the Fulkor Lib settings
   (see [Player options](commands.md#10-player-options)).

Not showing? The memosprite must belong to you (you summoned it), the place must not be `off` in your settings, and
menus hide every HUD. An empty circle means the picture was not found: check the path (`textures/gui/` + the icon id's
path + `.png`) and that the resource pack is on.

### Looks: `assets/<ns>/...` (needs GeckoLib)
Models are made in Blockbench with the GeckoLib plugin ("GeckoLib Animated Model", entity type) and exported
from there. For memosprite `<ns>:<name>`:

| File | What it is |
|---|---|
| `assets/<ns>/geo/memosprite/<name>.geo.json` | The model |
| `assets/<ns>/animations/memosprite/<name>.animation.json` | Its animations (optional) |
| `assets/<ns>/textures/memosprite/<name>.png` | Its texture |
| `assets/<ns>/lang/en_us.json` | Its name: `"memosprite.<ns>.<name>": "Turret"` (without one, the id's name is shown) |

No model file = invisible. GeckoLib (4.9 or newer) is only needed by players who should see memosprites: without
it everything still works, memosprites just can't be seen.

Animations are played by name, all optional:

| Animation | When |
|---|---|
| `idle` | Looping while it stands still |
| `walk` | Looping while it moves (falls back to `idle`) |
| `skill_1`, `skill_2`, `skill_3` | Once, when that slot is used |
| `on_summon`, `on_resummon`, `on_target` | Once, when that slot is used (only if the slot has a power that fired) |

### Riding it: `ride`
A memosprite with a `ride` block can be ridden (a Mavuika-style mount): right-click it (or use `ride_memosprite`) to
get on, sneak to get off. The driver steers it like a horse (it turns where they look; WASD, the sprint key for
`sprint_speed`, the jump key to jump). Its AI pauses while ridden (no targets, no skills of its own) and picks up
again after.
```json
"ride": {
  "speed": 0.35,
  "sprint_speed": 0.6,
  "jump": 2,
  "step_height": 1,
  "seats": [
    { "x": 0, "y": 1.0, "z": 0.2 },
    { "x": 0, "y": 1.0, "z": -0.6 }
  ],
  "allow_rider": "party",
  "rider_attacks": true,
  "rider_actives": true,
  "allow_rider_actives": [],
  "memosprite_skills": false,
  "allow_memosprite_skills": []
}
```

| Field | Default | Description |
|---|---|---|
| `speed` | `0.3` | 0 to 2: its speed while ridden (movement speed attribute value; a player walks at 0.1, a horse is about 0.225). |
| `sprint_speed` | `0` | 0 to 4: its speed while the driver holds sprint. 0 or left out = no special sprint speed. |
| `jump` | `1` | 0 to 20: jump height in blocks (0 = can't jump). |
| `step_height` | `1` | 0 to 4: blocks it walks up without jumping. |
| `seats` | one seat at its height | 1 to 8 seats, one offset each: `x` right (+) / left (-), `y` up, `z` forward (+) / back (-), in blocks, turning with it. The number of seats is how many can ride at once. The first seat is the driver's. |
| `allow_rider` | `memomaster` | Who may get on: `memomaster`, `party` (the memomaster and their party), `all`. |
| `rider_attacks` | `true` | `false` = riders can't hit, shoot (bows, crossbows, tridents, catalysts) or place blocks. |
| `rider_actives` | `true` | `false` = riders' Apoli active powers (keys) don't fire, except `allow_rider_actives` and any power using `ride_memosprite`. |
| `allow_rider_actives` | none | Power ids (one or a list) riders may still use with `rider_actives: false`. |
| `memosprite_skills` | `false` | `true` = riders can make it use its slots with `cast_memosprite_skill` (aimed at what the rider looks at). While ridden, only riders can. |
| `allow_memosprite_skills` | all | Only these slots (one name or a list, e.g. `["skill_1", "skill_3"]`). |

**Driver and seats.** The memomaster always drives when riding it; otherwise whoever got on first. The others take
the next seats in the order they got on.

**Damage** works like a horse: a hit on the rider hurts the rider, a hit on the mount hurts the mount (elements and
reactions too). Fall damage while ridden hurts the mount and its riders. Use `invulnerable` for a mount that can't be
hurt. Speed also follows its movement speed attribute: a power that raises it by 50% makes it ride 50% faster.

**Gliding, flying and other movement** are powers on the memosprite (its slots, e.g. `general_power`), using the
`fulkor_lib:rider_input` condition to react to the driver's keys. A glide that falls slowly and goes faster while
the driver holds jump in the air:
```json
{ "type": "apoli:modify_falling", "velocity": 0.01, "take_fall_damage": false,
  "condition": { "type": "apoli:and", "conditions": [
    { "type": "fulkor_lib:rider_input", "jump": true },
    { "type": "apoli:on_block", "inverted": true } ] } }
```
```json
{ "type": "apoli:attribute",
  "modifier": { "attribute": "minecraft:generic.movement_speed", "operation": "multiply_total_multiplicative", "value": 0.6 },
  "condition": { "type": "apoli:and", "conditions": [
    { "type": "fulkor_lib:rider_input", "jump": true },
    { "type": "apoli:on_block", "inverted": true } ] } }
```

**`fulkor_lib:rider_input`** (entity condition, on a ridden memosprite)
```json
{ "type": "fulkor_lib:rider_input", "jump": true, "sprint": false }
```

| Field | Default | Description |
|---|---|---|
| `jump`, `sprint`, `forward`, `back`, `left`, `right` | (any) | `true` = the driver holds that key, `false` = doesn't. Every given one must match; none given = someone drives it. False when nobody rides it. |

**Tutorial: a two-seat glider mount.** The files in your pack (`my_pack`):

1. The memosprite, `data/my_pack/fulkor_lib/memosprite/glider.json`: rideable, two seats, the party may ride, no
   fighting from its back, and two movement powers in `general_power`:
```json
{
  "movement": "follow",
  "targetable": false,
  "invulnerable": true,
  "base_movement_speed": 0.3,
  "width": 1.2,
  "height": 1.0,
  "general_power": ["my_pack:glider/glide", "my_pack:glider/glide_speed"],
  "skill_1": "my_pack:glider/screech",
  "ride": {
    "speed": 0.3,
    "sprint_speed": 0.5,
    "jump": 2,
    "seats": [ { "y": 1.0, "z": 0.2 }, { "y": 1.0, "z": -0.6 } ],
    "allow_rider": "party",
    "rider_attacks": false,
    "memosprite_skills": true
  }
}
```

2. The glide, `data/my_pack/powers/glider/glide.json`: falls slowly while the driver holds jump in the air:
```json
{ "type": "apoli:modify_falling", "hidden": true, "velocity": 0.01, "take_fall_damage": false,
  "condition": { "type": "apoli:and", "conditions": [
    { "type": "fulkor_lib:rider_input", "jump": true },
    { "type": "apoli:on_block", "inverted": true } ] } }
```

3. Faster while gliding, `data/my_pack/powers/glider/glide_speed.json` (+60% movement speed = +60% ride speed):
```json
{ "type": "apoli:attribute", "hidden": true,
  "modifier": { "attribute": "minecraft:generic.movement_speed", "operation": "multiply_total_multiplicative", "value": 0.6 },
  "condition": { "type": "apoli:and", "conditions": [
    { "type": "fulkor_lib:rider_input", "jump": true },
    { "type": "apoli:on_block", "inverted": true } ] } }
```

4. Two powers on the player's origin: one key to call it and get on or off, and one key for its skill while riding:
```json
{ "type": "apoli:active_self", "key": "key.origins.quaternary_active",
  "entity_action": { "type": "fulkor_lib:ride_memosprite", "memosprite": "my_pack:glider" } }
```
```json
{ "type": "apoli:active_self", "key": "key.origins.quinary_active",
  "entity_action": { "type": "fulkor_lib:cast_memosprite_skill", "slot": "skill_1" } }
```
(`my_pack:glider/screech` is any active power, like the memosprite's other skills.) Party members get on by
right-clicking it; everyone gets off by sneaking. Tip: don't put the ride key on the same physical key as another
active power (check the Controls screen), or pressing that power also gets you off.

### Actions
**`fulkor_lib:summon_memosprite`** (entity: the entity becomes the memomaster)
```json
{ "type": "fulkor_lib:summon_memosprite", "memosprite": "my_pack:turret", "position": "look", "distance": 16 }
```

| Field | Default | Description |
|---|---|---|
| `memosprite` | (required) | Its id. |
| `position` | `front` | `front` (`distance` blocks ahead, default 2), `self` (at the memomaster), `look` (where they aim, up to `distance` blocks, default 16). It's put on the ground there, out of walls. |
| `distance` | see `position` | 0 to 64 blocks. |

**`fulkor_lib:ride_memosprite`** (entity: the entity must be a player)
```json
{ "type": "fulkor_lib:ride_memosprite", "memosprite": "my_pack:bike" }
```

| Field | Default | Description |
|---|---|---|
| `memosprite` | (required) | Its id; needs a `ride` block. |
| `summon` | `true` | None of it out = summon it at the player first. |
| `toggle` | `true` | Already riding it = get off instead (so one key gets on and off). |

**`fulkor_lib:dismiss_memosprite`** (entity)
```json
{ "type": "fulkor_lib:dismiss_memosprite", "memosprite": "my_pack:turret" }
```
`memosprite` = that one; none = the oldest. `"all": true` = all of them (or all with that id). Reason `dismissed`.

**`fulkor_lib:target_memosprite`** (bi-entity: actor = the memomaster, target = what to go for)
```json
{ "type": "apoli:raycast", "distance": 32, "entity": true, "block": false,
  "bientity_action": { "type": "fulkor_lib:target_memosprite", "memosprite": "my_pack:wolf",
                       "target_condition": { "type": "apoli:entity_group", "group": "undead" } } }
```
`memosprite` = only that one; none = all of the memomaster's memosprites. `target_condition` is checked on the
target first. Their `on_target` slot is used when the target is new. Allies can be targets too (for healers).

**`fulkor_lib:cast_memosprite_skill`** (entity: the memomaster, or a rider)
```json
{ "type": "fulkor_lib:cast_memosprite_skill", "memosprite": "my_pack:turret", "slot": "skill_2" }
```
Asks the memosprite's AI to use that slot. It doesn't force it: the request waits up to 5 seconds for the slot to
be ready and, if the skill needs a target, for one in range (the memosprite walks closer if it can), then it is
dropped. Asked skills go before its own choices and ignore `only_in_combat`. `slot`: any slot name; other slots
than `skill_1..3` are simply used as soon as one of their powers can fire (within the 5 seconds). `memosprite` left
out = all of yours.

**Riders:** used by someone riding a memosprite (with `memosprite` left out, or that one's id), the
mount uses the slot right away, aimed at what the rider looks at (up to 32 blocks), if its `ride` block allows it
(`memosprite_skills`, `allow_memosprite_skills`). While a memosprite is ridden, requests from anyone else are ignored.

**`fulkor_lib:at_memosprite_target`** (entity: a memosprite, or a memomaster)
```json
{ "type": "fulkor_lib:at_memosprite_target",
  "bientity_action": { "type": "apoli:damage", "amount": 4, "damage_type": "minecraft:mob_attack" } }
```
Runs a bi-entity action on what a memosprite is aimed at.

- **In a memosprite's own power** (a skill): on the targets its AI picked for this skill use (up to `count`), or,
  when it has none (a `global` skill, a slot without hints), on its current target. The memosprite is the actor.
- **In the memomaster's power:** on the current target of each of their memosprites. `actor` picks who acts.

| Field | Default | Description |
|---|---|---|
| `bientity_action` | (required) | Runs with actor = see `actor`, target = the target. |
| `memosprite` | any | Memomaster side: only these memosprites (one id or a list). |
| `actor` | `self` | Memomaster side: `self` (the memomaster acts: "I dash to my turret's target") or `memosprite` (the memosprite acts: "my turret blasts its target"). In a memosprite's power the memosprite always acts. |
| `target_condition` | none | Only targets passing this. |

The targets of a skill use stay until its next skill use, so a delayed action (`apoli:delay`) in the same power still
reaches them.


### Conditions

| Condition | Kind | Fields |
|---|---|---|
| `fulkor_lib:has_memosprite` | entity | `memosprite` (one id or a list; none = any), `comparison` (`>=`), `compare_to` (`1`): how many of those the entity has out. |
| `fulkor_lib:is_memosprite` | entity | `memosprite` (one id or a list; none = any memosprite). |
| `fulkor_lib:ally_memosprite` | bi-entity | The target is a memosprite of the actor. `include_party` (`false`): also memosprites of the actor's party members. |
| `fulkor_lib:has_memosprite_target` | entity | On a memosprite: it has a target (its last skill use's targets, or its current target). On a memomaster: one of their memosprites has a target. `memosprite` (one id or a list; memomaster side), `target_condition` (that target must pass it). |
| `fulkor_lib:memosprite_target` | bi-entity | The target is what the actor's memosprite is going after (actor = memomaster), or one of the actor's skill targets / its target (actor = memosprite). `memosprite` (one id or a list). Handy for "+20% damage to my turret's target". |

Memosprite conditions only know the answer on the server (`is_memosprite` works on both sides).

### Events
Every memosprite event goes to the memomaster, two ways:

- **`fulkor_lib:action_on_event`**, with the events `fulkor_lib:memosprite_summoned`, `memosprite_dismissed`,
  `memosprite_hit`, `memosprite_kill`, `memosprite_skill_use` (sender = the memosprite; for a dismissed memosprite
  that wasn't loaded there is no sender).
- **`fulkor_lib:action_on_memosprite`**, a power with filters:
```json
{
  "type": "fulkor_lib:action_on_memosprite",
  "event": "dismissed",
  "memosprite": "my_pack:turret",
  "reason": "killed",
  "entity_action": { "type": "apoli:execute_command", "command": "say My turret was destroyed!" }
}
```

| Field | Default | Description |
|---|---|---|
| `event` | (required) | One or a list: `summoned`, `dismissed`, `hit`, `kill`, `skill_use`. |
| `memosprite` | any | One id or a list. |
| `reason` | any | For `dismissed`, one or a list: `timeout`, `killed`, `replaced`, `dismissed`, `memomaster_died`, `memomaster_left`, `unloaded`, `swapped_out`, `left_team` (teams). |
| `slot` | any | For `skill_use`, one or a list of slots (`skill_1` ... `on_target`). |
| `target_condition` | none | For `hit` / `kill`: checked on the one hit or killed. |
| `entity_action` | none | Runs on the memomaster. |
| `memosprite_action` | none | Runs on the memosprite (if it's still there). |
| `bientity_action` | none | Actor = the memomaster, target = the memosprite. |
| `target_action` | none | For `hit` / `kill`: runs on the one hit or killed. |
| `cooldown` | `0` | Ticks between runs. |

### Checking what it's doing
`/fulkor_lib memosprite list` shows each memosprite with its AI's state: its target and distance, how far it has
chased, how many enemies it is ignoring, whether it is walking back, and asked skills still waiting.

---
