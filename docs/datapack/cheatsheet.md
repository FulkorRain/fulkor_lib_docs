# Every field for everything


- [How to read it](#how-to-read-it) 
- [Fields that exist on every power](#fields-for-any-power-file) 
- [Powers](#powers) 
- [Actions: damage, healing, stats](#actions-damage-healing-stats) [Actions: Lunar](#actions-lunar) · [Actions: fields](#actions-fields) · [Actions: memosprites](#actions-memosprites) · [Actions: hunts, effects, camera, poses](#actions-hunts-effects-camera-poses) · [Actions: teams, characters, the rest](#actions-teams-characters-the-rest) 
- [Conditions](#conditions) 
- [Damage conditions](#damage-conditions)
- [Events](#events) 
- [Damage types](#damage-types) 
- [Expressions](#expressions) 
- [Stats](#stats) 
- [Commands](#commands)

**Files:** [Weapon file](#weapon-file) · [Artifact set file](#artifact-set-file) · [Party type file](#party-type-file) · [Memosprite file](#memosprite-file) · [Wish banner file](#wish-banner-file) · [Domain file](#domain-file) · [Client settings file](#client-settings-file) · 

## Definitions
| Word | Means |
|---|---|
| **required** | You must include this field |
| none / any / not checked | Leave it out and nothing happens, or everything counts |
| list | One value, or several: `"pyro"` or `["pyro", "hydro"]`. "list of" = always write `[ ]` |
| element | `pyro` `hydro` `electro` `cryo` `anemo` `geo` `dendro` |
| category | `normal_attack` `charged_attack` `plunging_attack` `skill` `burst` `none` |
| reaction | `melt` `vaporize` `overloaded` `electro_charged` `superconduct` `frozen` `swirl` `crystallize` `shatter` `burning` `bloom` `quicken` `aggravate` `spread` `hyperbloom` `burgeon` `lunar_charged` `lunar_bloom` `lunar_crystallize` `stellar_conduct` `stellar_swirl` |
| memosprite slot | `skill_1` `skill_2` `skill_3` `on_summon` `on_resummon` `on_target` `general_power` |
| comparison | `<` `<=` `>` `>=` `==` `!=` |
| number / expression | `2` or `"0.5 * attribute[fulkor_lib:atk]"` |
| ticks | 20 = 1 second |
| colour | `"red"` or `"#RRGGBB"` |
| easing | `linear` `step` `catmullrom` `smoothstep` `smootherstep`, and `ease_in_` / `ease_out_` / `ease_in_out_` + `sine` `quad` `cubic` `quart` `quint` `expo` `circ` `back` `elastic` `bounce` |
| entity action | Runs on one entity. Bi-entity: between two, the **actor** and the **target** |

Every condition also takes `"inverted": true` (default false) to flip it. Powers also take Apoli's own fields (`name`, `description`, `hidden`, `condition`...).

## Fields for any power file
These go on **any** power, Apoli's too.

| Field | Value | Default | |
|---|---|---|---|
| `genshin_hud` | `skill` `burst` `burst_energy` | none | Which circle it drives. `burst_energy` = a resource |
| `field` | `on_field` `off_field` `dual_field` | on_field (weapon and artifact set powers: dual_field) | Teams: when it works. `genshin_info` is always on_field |
| `show_off_field` | true / false | false | Teams: its `hud_render` bar shows while benched (at most 2 per character) |

## Powers

### `genshin_info`
*power, entity condition.* Power: what this character is. Condition: every field you give must match; no field = "is a Genshin character".

| Field | Value | Default | |
|---|---|---|---|
| `character` | id | none | Character name. Finds `textures/gui/genshin/<character>/` pictures |
| `element` | element | none | Their element |
| `weapon` | `sword` `claymore` `polearm` `catalyst` `bow` | none | Their weapon type; other types can't be used. None = any |
| `rarity` | `default` `4` `5` | default | Stars. 4 and 5 must be owned to be picked (power only) |
| `portrait` | texture id | none | Picture under `textures/gui/`, without .png (power only) |
| `nodkrai` | `none` `moonsign` `lunar` | none | 1 moonsign for the team. lunar = also unlocks Lunar Reactions. As a condition, `moonsign` matches both |
| `snezhnaya` | `none` `stellar` `radiance` `stellar_radiance` | none | stellar = Linchpin: the team gets Stellar-Conduct + Stellar Swirl. radiance = can be in a Radiance state |
| `weapon_group` | application cooldown group | `default` | The element application cooldown (ICD) group of this character's Genshin bow and catalyst hits (power only) |
| `team_group` | text, list | none | Groups this character belongs to (e.g. `my_pack:hexerei`), for `in_team`. As a condition: the on-field character is in one of them |

### `action_on_ability`
*power.* You use your Skill or Burst.

| Field | Value | Default | |
|---|---|---|---|
| `ability` | `skill` `burst` `both`, list | both | Which one |
| `power` | power id | none | Watch any cooldown power instead of `ability` |
| `entity_action` | entity action | none | On you |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_nearby_ability`
*power.* Someone near you uses a Skill, Burst or memosprite skill.

| Field | Value | Default | |
|---|---|---|---|
| `ability` | `skill` `burst` `both` `memosprite_skill`, list | both | What they used |
| `slot` | memosprite slot, list | any | Only these slots (memosprite skills) |
| `who` | `any` `players` `memosprites` `party` `party_memosprites` `my_memosprites`, list | any | Who counts |
| `range` | blocks, 0+ | 16 | Never more than 25 |
| `include_self` | true / false | false | Your own too |
| `user_condition` | entity condition | none | On the one who used it |
| `bientity_condition` | bi-entity condition | none | Actor = you, target = them |
| `entity_action` | entity action | none | On you |
| `user_action` | entity action | none | On them |
| `bientity_action` | bi-entity action | none | Actor = you, target = them |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_event`
*power.* An event arrives (see Events).

| Field | Value | Default | |
|---|---|---|---|
| `event` | event id, list | **required** | Which events |
| `entity_action` | entity action | none | On you |
| `sender_action` | entity action | none | On the sender |
| `bientity_action` | bi-entity action | none | Actor = the sender, target = you |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_when_drained`
*power.* You lost health WITHOUT a hit: `set_health` lowering it, a negative `genshin_heal`, a direct negative `lifesteal`.

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `source_action` | entity action | none | On whoever caused it (you, for your own drain) |
| `bientity_action` | bi-entity action | none | Actor = them, target = you |
| `comparison` | comparison | >= | Compares the health lost (1 = half a heart) |
| `compare_to` | number / expression | not checked | With this |
| `source` | `set_health` `genshin_heal` `lifesteal`, list | any | What drained it |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_draining`
*power.* You drained someone that way (yourself too).

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `target_action` | entity action | none | On the drained one |
| `bientity_action` | bi-entity action | none | Actor = you, target = them |
| `comparison` | comparison | >= | Compares the health lost (1 = half a heart) |
| `compare_to` | number / expression | not checked | With this |
| `source` | `set_health` `genshin_heal` `lifesteal`, list | any | What drained it |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_when_healed`
*power.* `genshin_heal` heals you.

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `source_action` | entity action | none | On the healer |
| `bientity_action` | bi-entity action | none | Actor = the healer, target = you |
| `comparison` | comparison | >= | Compares the health healed |
| `compare_to` | number / expression | not checked | With this |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_healing`
*power.* You heal someone with `genshin_heal` (yourself too).

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `target_action` | entity action | none | On the one you healed |
| `bientity_action` | bi-entity action | none | Actor = you, target = them |
| `comparison` | comparison | >= | Compares the health healed |
| `compare_to` | number / expression | not checked | With this |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_when_shielded`
*power.* You get a Genshin shield (Crystallize too).

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `source_action` | entity action | none | On the giver |
| `bientity_action` | bi-entity action | none | Actor = the giver, target = you |
| `comparison` | comparison | >= | Compares the shield's HP |
| `compare_to` | number / expression | not checked | With this |
| `element` | element or `none`, list | any | The shield's element |
| `id` | id | any | The shield's id (Crystallize = `fulkor_lib:crystallize`) |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_shielding`
*power.* You give a Genshin shield (yourself too).

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `target_action` | entity action | none | On the one you shielded |
| `bientity_action` | bi-entity action | none | Actor = you, target = them |
| `comparison` | comparison | >= | Compares the shield's HP |
| `compare_to` | number / expression | not checked | With this |
| `element` | element or `none`, list | any | The shield's element |
| `id` | id | any | The shield's id |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_when_reacted`
*power.* A reaction happens on you.

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `attacker_action` | entity action | none | On whoever caused it |
| `bientity_action` | bi-entity action | none | Actor = the attacker, target = you |
| `reaction` | reaction, list | any | Which reactions |
| `element` | element or `physical`, list | any | The element that triggered it |
| `aura_element` | element or `quicken`, list | any | The aura it reacted with |
| `comparison` | comparison | >= | Compares the reaction's damage |
| `compare_to` | number / expression | not checked | With this |
| `gauge_comparison` | comparison | >= | Compares the gauge taken off the aura |
| `gauge_compare_to` | number / expression | not checked | With this |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_reaction`
*power.* You cause a reaction on something.

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `target_action` | entity action | none | On the one it happened on |
| `bientity_action` | bi-entity action | none | Actor = you, target = them |
| `reaction` | reaction, list | any | Which reactions |
| `element` | element or `physical`, list | any | The element that triggered it |
| `aura_element` | element or `quicken`, list | any | The aura it reacted with |
| `comparison` | comparison | >= | Compares the reaction's damage |
| `compare_to` | number / expression | not checked | With this |
| `gauge_comparison` | comparison | >= | Compares the gauge taken off the aura |
| `gauge_compare_to` | number / expression | not checked | With this |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_element_applied`
*power.* You apply an element (a Genshin hit with a gauge, Swirl's Cryo spread, the Stellar Vortex).

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `target_action` | entity action | none | On the one it was applied to |
| `bientity_action` | bi-entity action | none | Actor = you, target = them |
| `element` | element, list | any | Which element |
| `category` | category | any | The attack type |
| `comparison` | comparison | >= | Compares the gauge |
| `compare_to` | number / expression | not checked | With this |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_when_element_applied`
*power.* An element is applied to you.

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `attacker_action` | entity action | none | On the one who did it |
| `bientity_action` | bi-entity action | none | Actor = them, target = you |
| `element` | element, list | any | Which element |
| `category` | category | any | The attack type |
| `comparison` | comparison | >= | Compares the gauge |
| `compare_to` | number / expression | not checked | With this |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_when_damaged`
*power.* You take a Genshin hit (elemental, physical or reaction).

| Field | Value | Default | |
|---|---|---|---|
| `entity_action` | entity action | none | On you |
| `attacker_action` | entity action | none | On the attacker |
| `bientity_action` | bi-entity action | none | Actor = the attacker, target = you |
| `element` | element or `physical`, list | any | The hit's element |
| `category` | category | any | The attack type |
| `reaction_damage` | true / false | both | true = only reaction damage, false = only normal hits |
| `reaction` | reaction, list | any | Only damage from these reactions |
| `comparison` | comparison | >= | Compares the damage |
| `compare_to` | number / expression | not checked | With this |
| `gauge_comparison` | comparison | >= | Compares the gauge the hit applied |
| `gauge_compare_to` | number / expression | not checked | With this |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_memosprite`
*power.* Something happens with your memosprites.

| Field | Value | Default | |
|---|---|---|---|
| `event` | `summoned` `dismissed` `hit` `kill` `skill_use`, list | **required** | What happened |
| `memosprite` | memosprite id, list | any | Only these |
| `reason` | `timeout` `killed` `replaced` `dismissed` `memomaster_died` `memomaster_left` `unloaded` `swapped_out` `left_team`, list | any | Why it was dismissed |
| `slot` | memosprite slot, list | any | Which slot was used (skill_use) |
| `target_condition` | entity condition | none | On the one it hit / killed |
| `entity_action` | entity action | none | On you |
| `memosprite_action` | entity action | none | On the memosprite |
| `bientity_action` | bi-entity action | none | Actor = you, target = the memosprite |
| `target_action` | entity action | none | On the one it hit / killed |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `elemental_infusion`
*power.* Your physical attacks become elemental.

| Field | Value | Default | |
|---|---|---|---|
| `element` | element | your element | The new element |
| `categories` | list of categories | [normal_attack, charged_attack, plunging_attack] | Which attacks |
| `weapons` | list of weapon types | any | Only while holding these |
| `gauge` | 0 to 100 | 1 | Gauge applied |
| `group` | application cooldown group | `default` | Its element application cooldown (every 3rd hit or 2.5 s) |

### `application_cooldown`
*power.* Defines element application cooldown (ICD) groups. Holding it does nothing.

| Field | Value | Default | |
|---|---|---|---|
| `groups` | list of `{ "group", "ticks", "hits" }` | **required** | group: name, unique over all powers (`default` is the mod's). ticks: timer, default 50, 0 = none. hits: every Nth hit applies, default 3, 0 = none |

### `lifesteal`
*power.* Heals you by a share of the damage you really deal.

| Field | Value | Default | |
|---|---|---|---|
| `percent` | -100 to 100 | **required** | 0.2 = 20%. Negative = you lose health |
| `max_per_hit` | 0 to 10000 | no limit | Most health per hit |
| `damage_condition` | damage condition | none | Which damage counts |
| `bientity_condition` | bi-entity condition | none | Actor = you, target = the one hit |
| `target_condition` | entity condition | none | On the one hit |
| `categories` | list of categories | any | Attack types |
| `elements` | list of elements | any | Elements |
| `cooldown` | ticks, 0 to 72000 | 0 | Wait before it can heal again |
| `healing_bonus` | true / false | true | Your Healing Bonus counts |
| `negative_as_damage` | true / false | false | Negative: a real hit instead of lost health |

### `element_immunity`
*power.* Immune to elements.

| Field | Value | Default | |
|---|---|---|---|
| `elements` | list of elements | **required** | Which ones (not physical) |
| `immunity` | `aura` `full` | **required** | aura = never keeps that aura, full = no damage either |

### `disable_attack`
*power.* You can't attack normally.

| Field | Value | Default | |
|---|---|---|---|
| `hide_swing` | true / false | false | No swing animation |
| `allow_block_breaking` | true / false | true | Mining still works |
| `block_use` | `none` `mainhand` `offhand` `both` | none | Right-click blocked in that hand |
| `allow_use` | item / tag / list | none | Items that can still be used |

### `party_info`
*power.* Which kind of party this player can be in.

| Field | Value | Default | |
|---|---|---|---|
| `party_type` | party type id | **required** | E.g. `genshin` or `my_pack:raid` |
| `party_size` | 2 to 64 | the type's size | Own size, if the type allows it |

### `questline`
*power.* A questline with saved progress. The power's own condition locks it.

| Field | Value | Default | |
|---|---|---|---|
| `name` | text | none | Its name |
| `ordered` | true / false | true | Quests go in order |
| `action` | entity action | none | When every quest is done |
| `quests` | list of 1 to 20 quests | **required** | See the next two tables |

**questline > quests**

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | **required** | Its id |
| `name` | text | none | Its name |
| `ordered` | true / false | true | Progress goes in order |
| `condition` | entity condition | none | Must be true to progress |
| `action` | entity action | none | When it's complete |
| `progress` | list of 1 to 10 | **required** | See the next table |

**questline > quests > progress**

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | **required** | Its id |
| `name` | text | none | Its name |
| `max` | 1 to 9999 | 1 | How much is needed |
| `condition` | entity condition | none | Must be true to progress |
| `action` | entity action | none | When it's full |

### `screen_color`
*power.* Makes the screen grey except some colours.

| Field | Value | Default | |
|---|---|---|---|
| `keep` | colour, or the object below, list (max 99) | [red] | Colours that stay |
| `tolerance` | 0 to 0.5 | 0.06 | How similar a colour may be |
| `strength` | 0 to 1 | 1 | 1 = fully grey |
| `fade_in` | ticks, 0 to 1200 | 20 | Fading in |
| `fade_out` | ticks, 0 to 1200 | 20 | Fading out |

**screen_color > keep**

| Field | Value | Default | |
|---|---|---|---|
| `color` | colour | **required** | The colour |
| `tolerance` | 0 to 0.5 | the power's | Its own tolerance |
| `condition` | entity condition | none | Only kept while true |

### `sound_filter`
*power.* Changes how you hear sounds.

| Field | Value | Default | |
|---|---|---|---|
| `low_pass` | 0 to 1 | 1 | Lower = more muffled |
| `volume` | 0 to 4 | 1 | Volume |
| `pitch` | 0.5 to 2 | 1 | Pitch and speed |
| `categories` | `master` `music` `record` `weather` `block` `hostile` `neutral` `players` `ambient` `voice`, list | all | Which volume groups |
| `sounds` | sound id, list | all | Only these sounds |
| `exclude` | sound id, list | none | Never these |
| `fade_in` | ticks, 0 to 1200 | 20 | Fading in |
| `fade_out` | ticks, 0 to 1200 | 20 | Fading out |

### `action_on_lunar_summon`
*power.* Something happened to your team's Moondrifts, Thundercloud, Verdant Cores or Dew.

| Field | Value | Default | |
|---|---|---|---|
| `summon` | `moondrift` `thundercloud` `verdant_core` `verdant_dew`, list | any | Which one |
| `event` | `added` `refreshed` `removed`, list | any | What happened |
| `entity_action` | entity action | none | On you |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_genshin_hit`
*power.* You landed a hit: any Genshin hit (swings, bows, catalysts, skills, bursts, any genshin_damage) or a plain melee swing.

| Field | Value | Default | |
|---|---|---|---|
| `max_amount` | 0+ | 1 | How many targets of one attack trigger it. 0 = every target. One attack = one genshin_damage run, one cone, one arrow, one swing |
| `entity_action` | entity action | none | On you |
| `target_action` | entity action | none | On the one hit |
| `bientity_action` | bi-entity action | none | Actor = you, target = the one hit |
| `category` | category, list | any | The attack type |
| `element` | element or `physical`, list | any | The hit's element |
| `hit` | `direct` `reaction` `any` | direct | Reaction damage (Swirl, Overloaded...) only counts if asked |
| `player_attacks` | `none` `genshin_only` `all` | genshin_only | Plain melee swings: never, only with a Genshin weapon, or with anything |
| `target_condition` | entity condition | none | On the one hit |
| `bientity_condition` | bi-entity condition | none | Actor = you, target = the one hit |
| `damage_condition` | damage condition | none | Checked on the hit |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `action_on_bond_of_life`
*power.* Your Bond of Life was applied, absorbed a heal, was cleared (paid off / modified to 0) or ran out.

| Field | Value | Default | |
|---|---|---|---|
| `event` | `applied` `absorbed` `cleared` `expired`, list | any | What happened |
| `entity_action` | entity action | none | On you |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

### `pneuma_ousia`
*power, entity + bi-entity condition.* Arkhe. Power: you have Pneuma or Ousia; the opposite force (apply_pneuma_ousia) removes it for a while; the first one counts. Condition: checks it (second table; bi-entity = the target).

| Field | Value | Default | |
|---|---|---|---|
| `energy` | `pneuma` `ousia` | **required** | Your energy |
| `removal_duration` | ticks, 1+ | 100 | How long it stays removed |
| `action_on_removal` | entity action | none | On you, when it's removed |
| `action_on_regain` | entity action | none | On you, when it comes back |
| `visible` | true / false | true | A glow in the energy's colour, only for players who can see you, off while removed |

**pneuma_ousia (condition)**

| Field | Value | Default | |
|---|---|---|---|
| `energy` | `pneuma` `ousia` | either | Which one |
| `state` | `active` `removed` `any` | active | active = has it now, removed = neutralized and waiting |

### `action_on_stellar_vortex`
*power.* Your Stellar Vortex appeared, levelled up or exploded.

| Field | Value | Default | |
|---|---|---|---|
| `event` | `appeared` `levelled` `exploded`, list | any | What happened |
| `entity_action` | entity action | none | On you |
| `cooldown` | ticks, 0+ | 0 | Wait before it can trigger again |

## Actions: damage, healing, stats

### `genshin_damage`
*entity + bi-entity action.* Deals Genshin damage. Bi-entity: actor hits target.

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | Base damage |
| `element` | element or `physical` | the user's element | The element |
| `gauge` | 0 to 10 | 1 | How much element is applied |
| `apply_element` | true / false | true | false = no aura, no reaction |
| `lunar_damage` | `none` `lunar_charged` `lunar_bloom` `lunar_crystallize` | none | Direct Lunar damage; sets the element too |
| `stellar_damage` | `none` `stellar_conduct` `stellar_swirl` | none | Direct Stellar damage. stellar_conduct: Cryo / Electro hits, stellar_swirl: Anemo / Cryo hits; others = a normal hit |
| `category` | category | none | Attack type, for DMG bonuses |
| `scaling` | `{ "atk": 1.0, "def":, "hp":, "elemental_mastery": }` | {} | Share of the user's stats added. Values can be expressions |
| `bientity_action` | bi-entity action | none | After it lands. Actor = the user, target = the one hit |
| `invulnerability_frames` | `default` `ignore` `ignore_default` | default | ignore = always lands and blocks nothing. ignore_default = always lands, then blocks like a normal hit |
| `stats_from` | `owner` `active` | owner | Teams: the power's own character, or the one on field |
| `group` | application cooldown group | none | Element application cooldown (ICD). `default` = every 3rd hit or 2.5 s. None = every hit applies |

### `bond_of_life`
*entity + bi-entity action, entity + bi-entity condition.* Action: a healing debt, every heal pays it first, even at full health; only a stronger bond replaces one; death clears it. Condition: checks it (second table). Bi-entity: the target.

| Field | Value | Default | |
|---|---|---|---|
| `amount` | 1 to 99, number / expression | **required** | Minecraft health (1 = half a heart). Worked out once, on the one it goes on |
| `duration` | ticks, 1+ | 1200 | How long it lasts (pauses while unloaded) |

**bond_of_life (condition)**

| Field | Value | Default | |
|---|---|---|---|
| `comparison` | comparison | >= | How it's compared (0 = none) |
| `compare_to` | number | 0 | With this |

### `modify_bond_of_life`
*entity + bi-entity action.* Changes a Bond of Life. Nothing happens without one. Bi-entity: on the target.

| Field | Value | Default | |
|---|---|---|---|
| `amount` | -99 to 99, number / expression | **required** | Health |
| `operation` | `add` `set` | add | 0 or less clears it |

### `apply_pneuma_ousia`
*entity + bi-entity action.* Arkhe: hits with Pneuma or Ousia. Opposite = removes theirs. Entity: on itself. No energy = nothing.

| Field | Value | Default | |
|---|---|---|---|
| `energy` | `pneuma` `ousia` | **required** | The force |
| `success_action` | bi-entity action | none | Opposite energy, removed. Actor = you, target = them |
| `fail_action` | bi-entity action | none | Same energy |
| `on_cooldown_action` | bi-entity action | none | Theirs is already removed |

### `genshin_heal`
*entity + bi-entity action.* Heals (amount + scaling) x (1 + Healing Bonus).

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | Base health (negative = health taken directly) |
| `scaling` | object | {} | Same as in genshin_damage |
| `can_kill` | true / false | false | Negative amount: false = stops at half a heart |

### `genshin_shield`
*entity + bi-entity action.* Gives a shield of (amount + scaling) x (1 + Shield Strength) HP.

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | Base HP |
| `scaling` | object | {} | Same as in genshin_damage |
| `duration` | ticks, 1+ | **required** | How long |
| `id` | id | none | The same id replaces the old one |
| `element` | element or `none` | none | 20% less damage from that element |

### `set_health`
*entity + bi-entity action.* Sets health exactly.

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | Read on the entity that changes |
| `can_kill` | true / false | false | false = never below 0.5 |

### `modify_energy`
*entity + bi-entity action.* Gives, takes or sets Burst energy.

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | How much (negative = take) |
| `operation` | `add` `set` | add | |
| `mode` | `instant` `particles` | instant | particles = fly to the receiver |
| `count` | 1 to 20 | 1 | Particles the amount is split into |
| `element` | element or `white` | the receiver's element | Same element 120%, other 60%, white 100% |
| `scale_with_energy_recharge` | true / false | true | Energy Recharge counts |
| `on` | `target` `actor` | target | Who gets it |
| `receivers` | `team` `active` | team | Whole team, or only the on-field character |
| `delay` | ticks, 0 to 1200 | 20 | Particles wait this long |
| `speed` | 0.05 to 10 | 1 | Particle flight speed (1 = half a second) |

### `modify_attribute`
*entity action.* Adds, removes or sets a stat.

| Field | Value | Default | |
|---|---|---|---|
| `attribute` | Fulkor stat or attribute id | **required** | `atk` or `minecraft:generic.movement_speed` |
| `mode` | `add` `remove` `set` | add | set = changes the base value |
| `amount` | number / expression | **required** except for remove | 0.2 = 20% for percent |
| `operation` | `flat` `percent` `multiply_total` `base` | flat | base = Fulkor stats only. remove without it = all of them |
| `duration` | ticks, 0+ | 0 | 0 = until removed |
| `id` | id | **required** except for set | The same id refreshes or stacks |
| `stacks` | 1 to 40 | 1 | Most stacks. remove: how many, default all |
| `timer` | `individual` `shared` | individual | Each stack its own time, or all together |
| `scope` | `personal` `team` `others` | personal | Teams: that character, everyone, everyone else |

### `apply_power`
*entity action.* Gives a power for a while.

| Field | Value | Default | |
|---|---|---|---|
| `power` | power id | **required** | Which power |
| `duration` | ticks, 0+ | 0 | 0 = until removed |
| `id` | id | **required** | Also its Apoli source. Same id = refresh |
| `scope` | `personal` `team` `others` | personal | Same as modify_attribute |

### `projectile_rain`
*entity + bi-entity action.* Things fall from the sky.

| Field | Value | Default | |
|---|---|---|---|
| `on` | `self` `target` | self | Where |
| `follow` | true / false | false | Follows them |
| `count` | 1 to 200 | 12 | How many |
| `interval` | ticks, 0 to 200 | 3 | Between drops |
| `radius` | 0 to 32 | 5 | Area |
| `height` | 1 to 64 | 14 | Fall height |
| `fall_speed` | 0.05 to 8 | 1.5 | Blocks per tick |
| `slant` | 0 to 60 degrees | 0 | Angle |
| `damage` | object below | **required** | The hits |
| `impact_radius` | 0 to 16 | 2.5 | Hit area of each drop |
| `max_hits` | 1 to 200 | 1 | Most hits per target for the whole rain |
| `include_self` | true / false | false | Can hit you |
| `target_condition` | entity condition | none | Who can be hit |
| `bientity_action` | bi-entity action | none | Per hit |
| `impact_action` | entity action | none | At each landing spot |
| `look` | object below | {} | How it looks |

**projectile_rain > damage**

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | Base damage |
| `scaling` | object | {} | Same as in genshin_damage |
| `element` | element or `physical` | the user's element | The element |
| `gauge` | 0 to 10 | 1 | Gauge applied |
| `category` | category | none | Attack type |

**projectile_rain > look**

| Field | Value | Default | |
|---|---|---|---|
| `item` | item | none | The item that falls |
| `scale` | 0.05 to 16 | 1 | Size |
| `rotation` | [x, y, z] | [0, 0, 45] | Turn in degrees |
| `display` | item display context | none | Model display (`thirdperson_righthand`...) |
| `glint` | true / false | false | Enchanted glow |
| `impact_effect` | effect id | none | Effekseer effect when landing |
| `trail_particle` | particle | none | While falling |
| `impact_particle` | particle | none | When landing |
| `impact_sound` | sound id | none | When landing |

### `plunging_attack`
*entity action.* Starts a plunge. Needs a Genshin weapon in hand and 3 blocks of height.

| Field | Value | Default | |
|---|---|---|---|
| `fall_speed` | 0.2 to 4 | 1.5 | Blocks per tick |
| `aoe_radius` | 0 to 16 | 2.5 | Landing area |
| `direct_damage` | object below | none | Whoever you fall through |
| `landing_damage` | object below | none | Everyone in the area |
| `start_action` | entity action | none | When it starts |
| `land_action` | entity action | none | When you land |
| `low_land_action` | entity action | none | When you land from less than 5 blocks |

**plunging_attack > direct_damage / landing_damage**

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | Base damage |
| `gauge` | 0 to 10 | 1 | Gauge applied |
| `scaling` | object | {} | Same as in genshin_damage |
| `bientity_action` | bi-entity action | none | Per hit |

## Actions: Lunar

### `modify_moonsign`
*entity action.* More or fewer moonsigns for a while (the total stays 0 to 4).

| Field | Value | Default | |
|---|---|---|---|
| `amount` | number / expression | **required** | Negative = fewer |
| `duration` | ticks, 1+ | **required** | Also ends on death and logout |
| `id` | id | none | The same id refreshes instead of adding up |

### `modify_lunar_summon`
*entity action.* Adds or removes the team's Lunar things.

| Field | Value | Default | |
|---|---|---|---|
| `summon` | `moondrift` `thundercloud` `verdant_core` `verdant_dew` | **required** | Which one |
| `amount` | number / expression | **required** | Negative = remove (Verdant Cores explode) |
| `radius` | 0 to 64 | 15 | How far to look when removing, or for a monster to put a new cloud on. Not for Dew |
| `radius_targeting` | `nearest` `farthest` `oldest` `newest` | nearest | Which go first when removing. Not for Dew |

## Actions: fields

### `cast_field`
*entity + bi-entity action.* Puts an area in the world.

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | none | Its name, for removing and checking |
| `category` | text | none | One group |
| `categories` | list of text | [] | More groups |
| `on` | `self` (= `actor`) `target` | self | Where it is |
| `owner` | `self` (= `actor`) `target` | self | Whose field it is |
| `max_count` | 0 to 64 | 0 | Most per owner and id. 0 = no limit |
| `shape` | `sphere` `cube` `cylinder`, each + `_hollow` | sphere | Shape |
| `radius` | number, [x, y, z] or {x, y, z}, 0.1 to 64 | 3 | Size |
| `hollow_thickness` | 0.05 to 64 | 1 | Wall of hollow shapes |
| `offset` | number, [x, y, z] or {x, y, z} | 0 | Moves the centre |
| `duration` | ticks, 0+ | 100 | 0 = until removed |
| `follow` | true / false | false | Moves with `on` |
| `include_owner` | true / false | true | The owner counts too |
| `stack` | true / false | false | Same-id fields each do field_action |
| `stack_entry_leaving` | true / false | false | true = entry / leaving only once over all fields of that id |
| `entry_action` | bi-entity action | none | Someone enters. Actor = owner |
| `leaving_action` | bi-entity action | none | Someone leaves |
| `target_condition` | entity condition | none | Who counts |
| `bientity_condition` | bi-entity condition | none | Who counts |
| `field_action` | bi-entity action | none | Repeated on everyone inside |
| `ticks` | 1 to 72000 | 20 | How often field_action runs |
| `max_targets` | 0 to 1024 | 0 | 0 = everyone |
| `targeting` | `none` `nearest` `farthest` `random` | none | Who first, with max_targets |
| `tick_action` | block action | none | Repeated at the centre |
| `tick_interval` | 1 to 72000 | 20 | How often tick_action runs |
| `cast_block_action` | block action | none | At the centre when cast |
| `end_block_action` | block action | none | At the centre when it ends |
| `cast_entity_action` | entity action | none | On the owner when cast |
| `end_entity_action` | entity action | none | On the owner when it ends |

### `remove_field`
*entity + bi-entity action.* Removes fields.

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | any | Only this id |
| `category` | text | any | Only this group |
| `categories` | list of text | [] | Any of these groups |
| `on` | `self` (= `actor`) `target` | target | Whose fields |
| `removal_order` | `oldest` `newest` | oldest | Which first |
| `amount` | 0+ | 1 | 0 = all |

## Actions: memosprites

### `summon_memosprite`
*entity action.* Summons one.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id | **required** | Which one |
| `position` | `front` `self` `look` | front | Where |
| `distance` | 0 to 64 | 2 (front), 16 (look) | How far |

### `dismiss_memosprite`
*entity action.* Sends one away.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id | the oldest | Which one |
| `all` | true / false | false | All of them |

### `target_memosprite`
*bi-entity action.* Actor = the memomaster, target = its new target.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id | all of yours | Which one |
| `target_condition` | entity condition | none | Checked on the target |

### `cast_memosprite_skill`
*entity action.* Asks it to use a slot.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id | all of yours | Which one |
| `slot` | `skill_1` `skill_2` `skill_3` `on_summon` `on_resummon` `on_target` `general_power` | **required** | Which slot |

### `ride_memosprite`
*entity action.* Get on (players).

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id | **required** | Which one |
| `summon` | true / false | true | Summons it if it isn't out |
| `toggle` | true / false | true | Already riding = get off |

### `at_memosprite_target`
*entity action.* Runs something on what it's aiming at.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id, list | all | Used by the memomaster: which ones |
| `actor` | `self` `memosprite` | self | Who the actor is |
| `target_condition` | entity condition | none | On the target |
| `bientity_action` | bi-entity action | **required** | Target = its target |

## Actions: hunts, effects, camera, poses

### `hunt`
*bi-entity action.* Actor hunts target, with a trail.

| Field | Value | Default | |
|---|---|---|---|
| `permanent` | true / false | false | No time limit |
| `duration` | ticks, 1+ | 200 | How long |
| `max_range` | 2 to 128 | 48 | Farther = hidden |
| `update_ticks` | 2 to 200 | 10 | How often the path is updated |
| `draw_distance` | 0 to 128 | 24 | Trail length in blocks (0 = the whole way) |
| `color` | colour | #8E1B1B | Trail colour |
| `spacing` | 0.1 to 4 | 0.35 | Between particles |
| `height` | -1 to 4 | 0.15 | Above the ground |
| `visible_to` | `hunter` `target` `both` `party` `all` | hunter | Who sees it |
| `fallback` | `line` `none` | line | When there's no path |

### `remove_hunt`
*entity + bi-entity action.* Ends hunts. Bi-entity: the actor's hunt on the target, no fields.

| Field | Value | Default | |
|---|---|---|---|
| `role` | `hunter` `target` `both` | hunter | Entity action only: their hunts as what |

### `play_effect`
*entity + bi-entity action.* Effekseer effect (needs AAA Particles).

| Field | Value | Default | |
|---|---|---|---|
| `effect` | effect id | **required** | Which effect |
| `name` | id | none | To stop or change it later |
| `on` | `target` `actor` | target | On whom |
| `follow` | true / false | true | Moves with them |
| `head_space` | true / false | false | Turns with the head |
| `offset` | [x, y, z] | [0, 0, 0] | Position |
| `rotation` | [x, y, z] | [0, 0, 0] | Turn |
| `scale` | number | 1 | Size |
| `speed` | number | 1 | Speed |
| `params` | `{ "0": 1.0 }` | {} | Dynamic inputs 0 to 3 |
| `triggers` | number, list | [] | Triggers sent at the start |

### `stop_effect`
*entity + bi-entity action.* Stops a named effect.

| Field | Value | Default | |
|---|---|---|---|
| `name` | id | **required** | Its name |
| `on` | `target` `actor` | target | On whom |

### `trigger_effect`
*entity + bi-entity action.* Sends triggers to a named effect.

| Field | Value | Default | |
|---|---|---|---|
| `name` | id | **required** | Its name |
| `on` | `target` `actor` | target | On whom |
| `triggers` | number, list | **required** | Which triggers |

### `set_effect_params`
*entity + bi-entity action.* Changes a named effect's inputs.

| Field | Value | Default | |
|---|---|---|---|
| `name` | id | **required** | Its name |
| `on` | `target` `actor` | target | On whom |
| `params` | `{ "0": 1.0 }` | **required** | Dynamic inputs 0 to 3 |

### `camera_shake`
*entity + bi-entity action.* Shakes a player's camera.

| Field | Value | Default | |
|---|---|---|---|
| `strength` | degrees | 2 | How strong |
| `ticks` | 1 to 1200 | 10 | How long |
| `speed` | number | 1 | How fast |
| `on` | `target` `actor` | target | Whose camera |

### `play_camera`
*entity + bi-entity action.* Moves a player's camera.

| Field | Value | Default | |
|---|---|---|---|
| `keyframes` | list, 1 to 256 | **required** | See the next table |
| `look` | `view` `at_self` `fixed` | view | Where it looks |
| `follow` | true / false | true | Moves with the player |
| `collision` | true / false | true | Doesn't go through walls |
| `on` | `target` `actor` | target | Whose camera |

**play_camera > keyframes (a value you leave out passes smoothly between the keys that do set it)**

| Field | Value | Default | |
|---|---|---|---|
| `time` | ticks, 0 to 12000 | **required** | When |
| `back` | blocks | not set | Behind you |
| `up` | blocks | not set | Above |
| `right` | blocks | not set | To the right |
| `pitch` | degrees | not set | Up / down |
| `yaw` | degrees | not set | Left / right |
| `roll` | degrees | not set | Tilt |
| `fov` | multiplier | not set | Zoom (1 = normal) |
| `easing` | easing | linear | How it moves to this key |

### `stop_camera`
*entity + bi-entity action.* Back to normal.

| Field | Value | Default | |
|---|---|---|---|
| `ticks` | 0 to 1200 | 5 | Over this long |
| `on` | `target` `actor` | target | Whose camera |

### `play_pose`
*entity + bi-entity action.* Poses a body.

| Field | Value | Default | |
|---|---|---|---|
| `parts` | `head` `body` `right_arm` `left_arm` `right_leg` `left_leg`, each `{ "pitch", "yaw", "roll" }` in degrees | **required** | Which parts. An angle you leave out stays as it was |
| `ticks` | 1 to 12000 | 20 | How long |
| `fade_in` | 0 to 1200 | 3 | Fading in |
| `fade_out` | 0 to 1200 | 5 | Fading out |
| `easing` | easing | ease_in_out_sine | For the fades |
| `additive` | true / false | false | Added to the normal pose |
| `on` | `target` `actor` | target | Who poses |

### `stop_pose`
*entity + bi-entity action.* Ends the pose.

| Field | Value | Default | |
|---|---|---|---|
| `on` | `target` `actor` | target | Whose |

## Actions: teams, characters, the rest

### `lock_team_swap`
*entity action.* No character swapping for a while.

| Field | Value | Default | |
|---|---|---|---|
| `ticks` | number / expression | **required** | How long |

### `replace_held`
*entity action.* Puts something else in the hand for a while. Needs `weapon` or `item`, not both.

| Field | Value | Default | |
|---|---|---|---|
| `id` | id | **required** | Its name |
| `weapon` | weapon id | none | A Genshin weapon |
| `item` | item | none | Any item |
| `duration` | ticks, 0+ | 0 | 0 = until it ends |
| `toggle` | true / false | false | Used again = ends it |

### `unlock_character`
*entity action.* A player gets a character.

| Field | Value | Default | |
|---|---|---|---|
| `character` | origin id | **required** | Which one |

### `lock_character`
*entity action.* A player loses a character.

| Field | Value | Default | |
|---|---|---|---|
| `character` | origin id | **required** | Which one |

### `modify_constellation`
*entity action.* Their current character's constellation.

| Field | Value | Default | |
|---|---|---|---|
| `amount` | whole number | **required** | How much (negative = lower) |
| `operation` | `add` `set` | add | |

### `modify_currency`
*entity action.* Their wallet.

| Field | Value | Default | |
|---|---|---|---|
| `currency` | `primogem` `wish` | **required** | Which one |
| `amount` | number / expression | **required** | How much |
| `operation` | `add` `set` | add | |

### `send_event`
*entity + bi-entity action.* Sends an event to `action_on_event`.

| Field | Value | Default | |
|---|---|---|---|
| `event` | event id | **required** | Any id you like |
| `on` | `target` `actor` | target | Who gets it |

### `enter_domain`
*entity action.* Goes into a domain (alone).

| Field | Value | Default | |
|---|---|---|---|
| `domain` | domain id | **required** | Which one |
| `level` | level id | none | Which level |

### `leave_domain`
*entity action.* Leaves the domain. No fields.

### `choice_menu`
*entity action.* Players: a card menu, each card runs an action. Death, logout or leaving the dimension skips it. A second one waits for the first.

| Field | Value | Default | |
|---|---|---|---|
| `cards` | list of cards | **required** | Each: `chance` (0 to 1, default 1), `condition` (checked on open; false = greyed), `title`, `description` (text), `sprite` (item id, `{"item"}` or `{"texture"}` under textures/gui/; default a stick), `entity_action` |
| `title` | text | "Choose" | The menu's title |
| `amount` | 1+ | 1 | Most cards picked |
| `minimum_amount` | 0+ | 1 | Cards needed before Done works; lowered to what can be picked. No Skip |
| `after_pick` | entity action | none | After Done, once the picked cards ran |
| `random_chance` | true / false | false | Each card rolls its `chance` to show |
| `chance_max_cards` | 0+ | 0 | With random_chance: at most this many winners show, picked at random. 0 = all |
| `time` | seconds, 0 to 3600 | 0 | 0 = no limit. Running out = random picks up to the minimum |

### `action_on_party`
*entity action.* Runs something on every party member.

| Field | Value | Default | |
|---|---|---|---|
| `bientity_action` | bi-entity action | **required** | Actor = you, target = the member |
| `leader_only` | true / false | false | Only works for the leader |
| `include_self` | true / false | true | You too |

### `quest_progress`
*entity action, entity condition.* Action: changes progress. Condition: checks it (second table).

| Field | Value | Default | |
|---|---|---|---|
| `questline` | power id | **required** | The questline power |
| `quest` | text | **required** | The quest's id |
| `progress` | list of 1 to 10 | **required** | `{ "id", "amount" }` or `{ "id", "set" }`. amount default 1, numbers or expressions |

**quest_progress (condition)**

| Field | Value | Default | |
|---|---|---|---|
| `questline` | power id | **required** | The questline power |
| `quest` | text | **required** | The quest's id |
| `progress` | list of 1 to 10 | quest is complete | `{ "id", "comparison" (>=), "compare_to" (required) }`, all must pass |

### `reset_questline`
*entity action.* Sets progress back to 0.

| Field | Value | Default | |
|---|---|---|---|
| `questline` | power id, list | **required** | Which ones |
| `quest` | text | all | Only this quest |
| `progress` | list of text | all | Only these (needs `quest`) |

## Conditions

### `in_team`
*entity + bi-entity condition.* How many of your team's slots match (players with a team only). Bi-entity: the target's team.

| Field | Value | Default | |
|---|---|---|---|
| `character` | origin id, list | any | Who |
| `slot` | 1 to 4, list | every slot | Which slots |
| `field` | `any` `on_field` `off_field` | any | Only the on-field one, or only benched ones |
| `element` | element, list | any | From their `genshin_info` |
| `weapon` | weapon type, list | any | From their `genshin_info` |
| `team_group` | text, list | any | From their `genshin_info` (one of these) |
| `comparison` | comparison | >= | How many matching slots |
| `compare_to` | 0 to 4 | 1 | With this |

### `affected_aura`
*entity + bi-entity condition.* Has an elemental aura. Bi-entity checks the target.

| Field | Value | Default | |
|---|---|---|---|
| `element` | element or `quicken`, list | any | Which aura |
| `comparison` | comparison | >= | Compares the gauge |
| `compare_to` | number / expression | not checked | With this |
| `frozen` | true / false | not checked | Must be Frozen, or must not |

### `moonsign`
*entity condition.* The team's moonsign.

| Field | Value | Default | |
|---|---|---|---|
| `comparison` | comparison | >= | Compares it |
| `compare_to` | 0 to 4 | **required** | With this |

### `lunar_summon`
*entity condition.* How many of the team's Lunar things there are.

| Field | Value | Default | |
|---|---|---|---|
| `summon` | `moondrift` `thundercloud` `verdant_core` `verdant_dew` | **required** | Which one |
| `comparison` | comparison | >= | Compares how many |
| `compare_to` | whole number | 1 | With this |

### `radiance`
*entity condition.* In a Radiance state (the team needs a radiance character). Checks the player, not one character.

| Field | Value | Default | |
|---|---|---|---|
| `radiance` | `stellar_conduct` `stellar_swirl`, list | any | Which one. Only one at a time: stellar_conduct wins |

### `polestar_field`
*entity condition.* Standing in a Polestar Field now (yours or a party member's). No fields.

### `stellar_vortex`
*entity condition.* The level of your own Stellar Vortex (0 = none).

| Field | Value | Default | |
|---|---|---|---|
| `comparison` | comparison | >= | Compares the level |
| `compare_to` | 0 to 6 | **required** | With this |

### `energy`
*entity condition.* Their Burst energy.

| Field | Value | Default | |
|---|---|---|---|
| `comparison` | comparison | >= | |
| `compare_to` | number / expression | **required** | |
| `of_max` | true / false | false | true = compare as a share: 0.5 = half |

### `constellation`
*entity condition.* Their current character's constellation.

| Field | Value | Default | |
|---|---|---|---|
| `comparison` | comparison | >= | |
| `compare_to` | 0 to 6 | **required** | |

### `matching_weapon`
*entity condition.* Holds a weapon of their own type.

| Field | Value | Default | |
|---|---|---|---|
| `hand` | `mainhand` `offhand` `either` `both` | mainhand | Which hand |

### `weapon_refinement`
*entity condition.* The held weapon's refinement.

| Field | Value | Default | |
|---|---|---|---|
| `comparison` | comparison | >= | |
| `compare_to` | 1 to 5 | **required** | |
| `hand` | `mainhand` `offhand` | mainhand | Which hand |
| `weapon` | weapon id, list | any | Only these weapons |

### `artifact_set`
*entity condition.* Wears pieces of a set.

| Field | Value | Default | |
|---|---|---|---|
| `set` | set id | **required** | Which set |
| `pieces` | 1 to 5 | 2 | At least this many |

### `currency`
*entity condition.* Their wallet.

| Field | Value | Default | |
|---|---|---|---|
| `currency` | `primogem` `wish` | **required** | Which one |
| `comparison` | comparison | >= | |
| `compare_to` | 0 to 99999 | **required** | |

### `has_character`
*entity condition.* Owns a character.

| Field | Value | Default | |
|---|---|---|---|
| `character` | origin id | **required** | Which one |

### `plunging`
*entity condition.* Is plunging. No fields.

### `in_domain`
*entity condition.* Is in a domain.

| Field | Value | Default | |
|---|---|---|---|
| `domain` | domain id | any | Only this one |

### `in_field`
*entity + bi-entity condition.* Is inside a field. Bi-entity: both in the same one.

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | any | Only this id |
| `category` | text | any | Only this group |
| `categories` | list of text | [] | Any of these groups |

### `field_owner`
*entity condition.* Owns a field that's out.

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | any | Only this id |
| `category` | text | any | Only this group |
| `categories` | list of text | [] | Any of these groups |

### `in_party`
*entity condition.* Is in a party.

| Field | Value | Default | |
|---|---|---|---|
| `party_type` | party type id | any | Only this type |

### `same_party`
*bi-entity condition.* Both are in the same party.

| Field | Value | Default | |
|---|---|---|---|
| `party_type` | party type id | any | Only this type |

### `party_size`
*entity condition.* How big their party is.

| Field | Value | Default | |
|---|---|---|---|
| `comparison` | comparison | >= | |
| `compare_to` | whole number | **required** | |

### `origin_in_party`
*entity condition.* Someone in the party has an origin.

| Field | Value | Default | |
|---|---|---|---|
| `origin` | origin id | **required** | Which one |
| `all` | true / false | false | Everyone must |
| `include_self` | true / false | false | You count too |
| `online_only` | true / false | false | Offline members don't count |

### `power_in_party`
*entity condition.* Someone in the party has a power.

| Field | Value | Default | |
|---|---|---|---|
| `power` | power id | **required** | Which one |
| `all` | true / false | false | Everyone must |
| `include_self` | true / false | false | You count too |
| `online_only` | true / false | false | Offline members don't count |

### `hunted`
*entity + bi-entity condition.* In a hunt. Bi-entity: the actor hunts the target, no fields.

| Field | Value | Default | |
|---|---|---|---|
| `role` | `hunter` `target` `both` | target | Entity only: as what |

### `has_memosprite`
*entity condition.* Has memosprites out.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id, list | any | Only these |
| `comparison` | comparison | >= | Compares how many |
| `compare_to` | whole number | 1 | |

### `is_memosprite`
*entity condition.* Is one.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id, list | any | Only these |

### `ally_memosprite`
*bi-entity condition.* The target is the actor's memosprite.

| Field | Value | Default | |
|---|---|---|---|
| `include_party` | true / false | false | Party members' too |

### `has_memosprite_target`
*entity condition.* Its memosprite has a target.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id, list | any | Only these |
| `target_condition` | entity condition | none | On the target |

### `memosprite_target`
*bi-entity condition.* The target is what the actor's memosprite is going for.

| Field | Value | Default | |
|---|---|---|---|
| `memosprite` | memosprite id, list | any | Only these |

### `rider_input`
*entity condition.* Keys of whoever drives this memosprite. All you give must match.

| Field | Value | Default | |
|---|---|---|---|
| `jump` | true / false | not checked | |
| `sprint` | true / false | not checked | |
| `forward` | true / false | not checked | |
| `back` | true / false | not checked | |
| `left` | true / false | not checked | |
| `right` | true / false | not checked | |

## Damage conditions

### `genshin_hit`
*damage condition.* Which Genshin hit it is. For `damage_condition` (like in `apoli:modify_damage_taken`). Nothing set = any Genshin hit.

| Field | Value | Default | |
|---|---|---|---|
| `element` | element or `physical`, list | any | The hit's element |
| `hit` | `any` `direct` `reaction` | any | A normal hit, or a reaction's own damage |
| `reaction` | reaction, list | any | That reaction's damage. Vaporize, Melt, Shatter, Aggravate, Spread: the hit they boosted |
| `lunar` | `lunar_charged` `lunar_bloom` `lunar_crystallize`, list, or `any` | not checked | Lunar damage, direct and reaction |
| `stellar` | `stellar_conduct` `stellar_swirl`, list, or `any` | not checked | Stellar damage, direct and reaction (Stellar Swirl) |
| `category` | category, list | any | The attack type |
| `from_self` | true / false | not checked | true = only damage you did to yourself |
| `player_attacks` | `none` `genshin_only` `all` | genshin_only | Plain melee swings (no infusion) count as a physical normal attack: never, only with a Genshin weapon in hand, or with anything |

## Events
For `action_on_event`. Your own ids work too, with `send_event`.

| Event | When | Sender |
|---|---|---|
| `fulkor_lib:catalyst_attack` | You throw a catalyst cone | you |
| `fulkor_lib:bow_normal_attack` | You fire a normal shot | you |
| `fulkor_lib:bow_charged_attack` | You fire a charged shot | you |
| `fulkor_lib:bow_charged_hit` | Your charged arrow hits someone | the one it hit |
| `fulkor_lib:bow_charged_impact` | Your charged arrow lands anywhere | a marker at that spot |
| `fulkor_lib:memosprite_summoned` `_dismissed` `_hit` `_kill` `_skill_use` | Your memosprites (like `action_on_memosprite`) | the memosprite |
| `fulkor_lib:party_join` `fulkor_lib:party_leave` | Someone joins / leaves your party | whoever it was |
| `fulkor_lib:domain_start` `_wave` `_complete` `_fail` | Your domain starts, starts a wave, is cleared, fails | none |

## Damage types
For Apoli's own damage conditions (the mod's own is `genshin_hit`):

| You want | `damage_condition` |
|---|---|
| Any elemental Genshin hit | `{ "type": "apoli:in_tag", "tag": "fulkor_lib:genshin" }` |
| Any reaction damage | `{ "type": "apoli:in_tag", "tag": "fulkor_lib:genshin_reaction" }` |
| One element's hits | `{ "type": "apoli:type", "damage_type": "fulkor_lib:genshin/pyro" }` |
| One element's reaction damage | `{ "type": "apoli:type", "damage_type": "fulkor_lib:genshin_reaction/pyro" }` |
| Moondrift orbs (Geo) | `{ "type": "apoli:type", "damage_type": "fulkor_lib:genshin_reaction/geo" }` |
| Physical `genshin_damage` | `{ "type": "apoli:type", "damage_type": "fulkor_lib:physical" }` |

## Expressions
| Value | Is |
|---|---|
| `genshin_energy` | Burst energy now |
| `genshin_energy_max` | Most Burst energy |
| `genshin_constellation` | The current character's constellation (0 to 6) |
| `genshin_moonsign` | The team's moonsign (0 to 4) |
| `genshin_verdant_dew` `genshin_verdant_cores` `genshin_moondrifts` | How many the team has |
| `genshin_polestar_stacks` | Your Polestar Field stacks now |
| `genshin_stellar_vortex_level` | Your Stellar Vortex's level (0 = none) |
| `genshin_bond_of_life` | Your Bond of Life (Minecraft health, 0 = none) |
| `attribute[fulkor_lib:atk]` | Any stat |

In bi-entity actions, `actor_` or `target_` in front picks a side: `target_genshin_energy`.

## Stats
For `modify_attribute`, artifact sets, weapons and `attribute[fulkor_lib:...]`. All start at 0. % stats are fractions (0.2 = 20%).

| Stat | |
|---|---|
| `atk` `def` `hp` | Base x (1 + percent) + flat. Percent does nothing without a base |
| `elemental_mastery` (or `em`) | Flat |
| `energy_recharge` | % |
| `damage_bonus` | % All hits, not reactions |
| `normal_attack_damage_bonus` `charged_attack_damage_bonus` `plunging_attack_damage_bonus` `skill_damage_bonus` `burst_damage_bonus` | % That attack type |
| `<element>_damage_bonus` | % The 7 elements and `physical` |
| `<element>_resistance` | % Less damage from it. The 7 elements and `physical` |
| `lunar_damage_bonus` | % All Lunar damage, direct and reaction |
| `lunar_charged_damage_bonus` `lunar_bloom_damage_bonus` `lunar_crystallize_damage_bonus` | % That kind of Lunar damage |
| `stellar_damage_bonus` | % All Stellar damage, direct and reaction |
| `stellar_conduct_damage_bonus` `stellar_swirl_damage_bonus` | % That kind of Stellar damage |
| `def_ignore` `res_pen` | % Ignores DEF, lowers RES |
| `shield_strength` | % `genshin_shield` (Crystallize: half) |
| `healing_bonus` | % `genshin_heal` |
| `<reaction>_damage_bonus` | % `vaporize` `melt` `aggravate` `spread` `overloaded` `electro_charged` `swirl` `shatter` `bloom` `hyperbloom` `burgeon` |

## Commands
All start with `/fulkor_lib`. **op** = needs op, everything else is for every player.

| Command | Who | |
|---|---|---|
| `domain start <domain>` | all | Starts it (a party leader: for everyone who accepts) |
| `domain start <domain> <player> [level]` | op | Sends them in right away, no cost or checks |
| `domain accept` / `decline` / `leave` | all | Answer your leader, or give up |
| `domain leave <player>` / `list` | op | Take someone out, see every domain |
| `artifact give <players> <set> [piece\|random]` | op | With 4 random substats |
| `artifact give <players> <set> <piece> <s1> <s2> <s3> <s4>` | op | With these substats |
| `artifact sets` / `open [player]` | op | Every set, open the menu |
| `weapon give <players> <weapon> [1-5]` / `list` | op | A weapon, at a refinement |
| `constellation get <target>` / `set <targets> <0-6>` | op | Of their current character |
| `constellation give <players> <character> [negative] [count]` | op | Stella Fortunas |
| `wallet get <player>` / `set` / `add <player> <primogem\|wish> <amount>` | op | Their wallet |
| `memosprite summon <memosprite> [memomaster]` | op | Summons one |
| `memosprite dismiss <memomaster> [<memosprite>\|all]` / `list` | op | Sends it away, see what they're doing |
| `field list` | op | Every field that's out |
| `lunar <entity>` | op | Moonsign, lunar characters, the Ascendant buff, and the cloud, cores, Dew and Moondrifts |
| `stellar <entity>` | op | Linchpins, Radiance, the Polestar Field and stacks, the Stellar Vortex |
| `party create` / `invite <player>` / `accept` / `leave` / `kick <name>` / `list` | all | Your party |
| `party edit ally_pvp <true\|false>` | all (leader) | Members can hurt each other |
| `party force_leave <player>` | op | Takes them out |
| `team set <player> <1-4> <origin>` / `clear` / `swap <player> <1-4>` | op | Their team |
| `team info <player>` | op | Team, cooldowns, stats, resonances |
| `team unlock` / `lock <player> <origin>` / `owned <player>` | op | 4 and 5-star characters they own |
| `team resonance <player> on\|off` | op | Elemental Resonance |
| `banner list` / `choices <player> <banner>` | op | Banners, what can be focused |
| `banner focus <player> <banner> <five\|four\|tier\|path> <ids>` | op | Sets a focus or the Path |
| `banner pull <player> <banner> <1-10>` | op | Pulls for them |
| `banner pity` / `history <player> <banner>` / `reset <player>` | op | Pity, last pulls, start over |

For stats, use Minecraft's own: `/attribute <target> fulkor_lib:<stat> get` (or `base set`, `modifier add`).

## Weapon file
`data/<ns>/fulkor_lib/weapon/<name>.json`

**Weapon**

| Field | Value | Default | |
|---|---|---|---|
| `name` | text | **required** | Shown name |
| `type` | `sword` `claymore` `polearm` `catalyst` `bow` | **required** | Weapon type |
| `damage` | 0 to 10000 | **required** | Damage of its hits |
| `attack_speed` | 0.05 to 20 | 1 | Attacks per second |
| `rarity` | 1 to 5 | 4 | Stars |
| `description` | list of text | [] | Tooltip lines |
| `stats` | list, below | [] | While in the main hand |
| `powers` | list of power ids | [] | While in the main hand |
| `stat_color` | colour | aqua | Colour of the stat lines |
| `refinements` | `{ "2": {...}, "5": {...} }` | {} | What changes at R2 to R5 |

**One of `stats`**

| Field | Value | Default | |
|---|---|---|---|
| `stat` | Fulkor stat | **required** | Which one |
| `amount` | number | **required** | 0.2 = 20% for % stats |
| `operation` | `flat` `percent` `multiply_total` `base` | flat | base = Base ATK and so on |
| `color` | colour | `stat_color` | This line's colour |
| `field` | `on_field` `off_field` `dual_field` | dual_field | Teams: when it counts |

**One refinement (a part you leave out comes from the rank below)**

| Field | Value | Default | |
|---|---|---|---|
| `description` | list of text | the rank below | Tooltip lines |
| `stats` | list, as above | the rank below | Stats |
| `powers` | list of power ids | the rank below | Powers |

## Artifact set file
`data/<ns>/fulkor_lib/artifact_set/<name>.json`

**Artifact set**

| Field | Value | Default | |
|---|---|---|---|
| `name` | text | **required** | Shown name |
| `pieces` | `{ "flower", "plume", "sands", "goblet", "circlet" }` | {} | Piece names |
| `two_piece` | bonus, below | nothing | With 2 pieces |
| `four_piece` | bonus, below | nothing | With 4 pieces |
| `random_drops` | true / false | true | Domains with `"sets": "all"` can drop it |
| `convertible` | true / false | true | Can be picked in the Bag's Conversion |

**`two_piece` / `four_piece`**

| Field | Value | Default | |
|---|---|---|---|
| `description` | text | none | Tooltip text |
| `stats` | list, below | [] | Stats |
| `powers` | list of power ids | [] | Powers |

**One of `stats`**

| Field | Value | Default | |
|---|---|---|---|
| `stat` | Fulkor stat | **required** | Which one |
| `amount` | number | **required** | 0.2 = 20% for % stats |
| `operation` | `flat` `percent` `multiply_total` `base` | flat | How it's added |
| `field` | `on_field` `off_field` `dual_field` | dual_field | Teams: when it counts |

## Party type file
`data/<ns>/fulkor_lib/party_type/<name>.json`

**Party type**

| Field | Value | Default | |
|---|---|---|---|
| `max_size` | 2 to 64 | 4 | Most members |
| `custom_size` | true / false | false | A `party_info` power may set its own size |
| `domains` | true / false | false | Can go into domains |

## Memosprite file
`data/<ns>/fulkor_lib/memosprite/<name>.json`

**Behaviour**

| Field | Value | Default | |
|---|---|---|---|
| `targetable` | true / false | true | Mobs can go for it |
| `invulnerable` | true / false | false | Takes no damage |
| `persistent` | true / false | false | Survives logout and restart |
| `friendly` | true / false | true | Never hurts your side |
| `target_friendly_mobs` | true / false | false | May go for cows and so on |
| `dismiss_on_swap` | true / false | false | Teams: gone when its character is swapped out |
| `movement` | `stationary` `follow` `free` | follow | How it moves |
| `targeting` | `auto` `manual` | auto | manual = only `target_memosprite` |
| `skill_casting` | `auto` `manual` `mixed` | auto | manual = only `cast_memosprite_skill` |
| `auto_skills` | memosprite slot, list | [] | With mixed: the ones it uses by itself |
| `hp_hearts` | `none` `on_summon` `always` | always | How your HP stat gives it hearts |

**Body**

| Field | Value | Default | |
|---|---|---|---|
| `stat_transfer` | 0 to 1000 | 100 | % of your stats it gets |
| `duration` | ticks, 1+ | no limit | How long it stays |
| `base_hearts` | 0.5 to 1024 | 10 | Hearts |
| `base_armor` | 0 to 30 | 0 | Armor |
| `base_movement_speed` | 0 to 2 | 0.25 | Speed |
| `width` | 0.1 to 8 | 0.6 | Hitbox |
| `height` | 0.1 to 8 | 1.8 | Hitbox |
| `model` | memosprite id | its own | Use another one's look |

**Slots (a power id or a list)**

| Field | Value | Default | |
|---|---|---|---|
| `skill_1` | power id, list | [] | Skill |
| `skill_2` | power id, list | [] | Skill |
| `skill_3` | power id, list | [] | Skill |
| `on_summon` | power id, list | [] | Used when summoned |
| `on_resummon` | power id, list | [] | Used when summoned again |
| `on_target` | power id, list | [] | Used on a new target |
| `general_power` | power id, list | [] | Always has them |

**Groups**

| Field | Value | Default | |
|---|---|---|---|
| `ai` | object, below | defaults | How it behaves |
| `skill_ai` | `{ "skill_1": {...}, "skill_2":, "skill_3": }` | none | How it uses each skill. Without it, it never uses that skill by itself |
| `hud` | object, below | defaults | Its circle on your screen |
| `ride` | object, below | can't be ridden | Riding it |

**`ai`**

| Field | Value | Default | |
|---|---|---|---|
| `type` | AI id | fulkor_lib:default | Which AI |
| `sight_range` | 1 to 64 | 16 | How far it sees |
| `max_chase` | 0 to 256 | 12 | How far it follows a target |
| `line_of_sight` | `enemy` `ally` `both` `none` | both | Whom it must be able to see |
| `enemy_pick` | `nearest` `spread` | nearest | spread = several memosprites pick different ones |
| `follow_distance` | 0 to 64 | 3 (free: 8) | How close it stays |
| `wander_distance` | 0 to 64 | 6 | Free: how far it wanders |
| `teleport_distance` | 2 to 256 | 24 | Farther = teleports to you |

**One skill in `skill_ai`**

| Field | Value | Default | |
|---|---|---|---|
| `kind` | `damage` `heal` `buff` | damage | What it is |
| `targets` | `enemy` `memomaster` `party` `global`, list | enemy | Who it's for |
| `allies` | `memomaster` `memosprite`, list | both | For party: which allies |
| `count` | 1 to 10 | 1 | Most targets |
| `range` | 0.5 to 64 | 4 | How close it has to be |
| `priority` | whole number | 1 | Lower goes first |
| `target_condition` | entity condition | none | On each target |
| `only_in_combat` | true / false | true | For buff and global |
| `cooldown` | ticks, 0 to 72000 | 0 | The AI's own wait |
| `duration` | ticks, 0 to 72000 | 0 | Doesn't pick the same target again for this long |

**`hud`**

| Field | Value | Default | |
|---|---|---|---|
| `icon` | texture id | &lt;ns&gt;:memosprite/&lt;name&gt; | Under `textures/gui/`, without .png |
| `inverted` | true / false | false | Arcs drain instead of filling |
| `bars` | `{ "skill_1": power id }` | {} | Shows a resource in that slot's arc |

**`ride`**

| Field | Value | Default | |
|---|---|---|---|
| `speed` | 0 to 2 | 0.3 | Walking |
| `sprint_speed` | 0 to 4 | 0 | 0 = can't sprint |
| `jump` | 0 to 20 | 1 | Blocks |
| `step_height` | 0 to 4 | 1 | Blocks it walks up |
| `seats` | list of 1 to 8 `{ "x": 0, "y": 1, "z": 0 }`, each -8 to 8 | one seat | x right, y up, z forward. The first one drives |
| `allow_rider` | `memomaster` `party` `all` | memomaster | Who may ride |
| `rider_attacks` | true / false | true | Riders can attack, shoot and place blocks |
| `rider_actives` | true / false | true | Riders' key powers work |
| `allow_rider_actives` | power id, list | [] | These work anyway |
| `memosprite_skills` | true / false | false | It may use its skills while ridden |
| `allow_memosprite_skills` | memosprite slot, list | [] | These a rider may use with `cast_memosprite_skill` |

## Wish banner file
`data/<ns>/fulkor_lib/banner/<name>.json`

Use **either** `type` (a ready-made banner) **or** `tiers` (your own).

The mod ships three: `fulkor_lib:character`, `fulkor_lib:weapon`, `fulkor_lib:constellation`. To turn one off, a datapack puts a file at the same path (`data/fulkor_lib/fulkor_lib/banner/character.json`...) with `{ "type": "character", "enabled": false }`. With every banner off, the Wishes button opens a screen saying there are no banners.

**Banner**

| Field | Value | Default | |
|---|---|---|---|
| `type` | `character` `weapon` `constellation` | none | A ready-made banner, see its fields below |
| `tiers` | list of tiers, below | none | Your own banner |
| `name` | text | by type | Shown name |
| `enabled` | true / false | true | false = hidden |
| `page` | 1+ | 1 | Which page of tabs |
| `order` | whole number | 0 | Lower comes first |
| `cost` | 0 to 1000 | 1 (constellation: 2) | Wishes per pull |
| `pity_group` | text | the type; custom: this banner | Banners with the same one share pity |
| `exclude` | list of ids | [] | Never drops these |
| `requires` | requirement or list, below | none | What you need to pull |

**One tier (one roll per list, from top to bottom)**

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | **required** | Its name |
| `stars` | whole number | 0 | Shown stars |
| `chance` | % | the rest | Chance per pull |
| `soft_pity` | object, below | none | Chance goes up |
| `hard_pity` | pulls | 0 | Sure at this many. 0 = off |
| `every` | pulls | 0 | Sure every this many. 0 = off |
| `focus` | object, below | none | Featured drops |
| `name` | text | none | Shown name |
| `drops` | drop or list, below | **required**, or `tiers` | What it gives |
| `tiers` | list of tiers | **required**, or `drops` | Another roll inside |

**`soft_pity`**

| Field | Value | Default | |
|---|---|---|---|
| `start` | pulls | 1 | From this pull |
| `step` | % | 0 | Added each pull |
| `max_bonus` | % | no limit | Most that is added |

**`focus`**

| Field | Value | Default | |
|---|---|---|---|
| `chance` | % | 50 | Chance for a featured one |
| `guarantee` | true / false | true | Lost = the next one is featured |
| `ids` | list of ids | the player picks | Fixed featured ones |
| `count` | 1+ | 1 | How many the player picks |
| `path_points` | 0+ | 0 | Points for a sure pick. 0 = off |
| `path_name` | text | "Path" | What the screen calls it |

**One drop**

| Field | Value | Default | |
|---|---|---|---|
| `type` | `character` `stella` `weapon` `item` `loot_table` `command` `nothing` | **required** | What it is |
| `weight` | 0+ | 1 | Against the tier's other drops |
| `name` | text | its own | Shown name |
| `icon` | item id | its own | Shown icon |
| `pool` | object, below | everything | character, stella, weapon: which ones |
| `rewards` | `{ "new": 0, "duplicate": 50, "maxed": 100 }` | as shown | character: Primogems. stella: only `maxed` |
| `item` | item id or object | **required** for item | Which item |
| `count` | 1+ | 1 | item: how many |
| `loot_table` | loot table id | **required** for loot_table | Which table |
| `command` | text, list | **required** for command | Runs as the player |

**`pool`**

| Field | Value | Default | |
|---|---|---|---|
| `ids` | list of ids | any | Only these |
| `rarity` | number, list | any | Only these stars |
| `owned` | true / false | both (stella: true) | Only owned, or only not owned |
| `below_constellation` | 0 to 6 | 0 = off (stella: 6) | Only characters below it |
| `exclude` | list of ids | [] | Not these |

**One requirement**

| Field | Value | Default | |
|---|---|---|---|
| `type` | `character` `stella` `weapon` | character | What is counted |
| `pool` | object, above | everything | Which ones |
| `count` | 1+ | 1 | At least this many |
| `message` | text | a default one | Shown when you can't pull |

**Only with `type`**

| Field | Value | Default | |
|---|---|---|---|
| `focus_five` | list of ids | the player picks | Fixed 5-star featured ones |
| `focus_five_count` | whole number | 2 (weapon: 3) | How many the player picks |
| `focus_four` | list of ids | the player picks | character, weapon: fixed 4-star ones |
| `focus_four_count` | whole number | 4 | character, weapon: how many the player picks |
| `min_eligible` | whole number | 5 | constellation: owned 5-stars below C6 you need |
| `odds` | object, below | {} | Chances, in % |
| `rewards` | object, below | {} | Primogems for duplicates |

**`odds` of character and weapon**

| Field | Value | Default | |
|---|---|---|---|
| `five_star` | % | 1 | 5-star chance |
| `four_star` | % | 6 (weapon: 5) | 4-star chance |
| `three_star` | % | 8 (weapon: 10) | 3-star chance |
| `soft_pity_start` | pulls | 75 (weapon: 65) | 5-star chance goes up from here |
| `soft_pity_step` | % | 3 | By this much |
| `hard_pity` | pulls | 90 (weapon: 80) | Sure 5-star |
| `four_star_every` | pulls | 10 | Sure 4-star |
| `five_focus_chance` | % | 50 (weapon: 75) | The 5-star is featured |
| `four_focus_chance` | % | 75 | The 4-star is featured |
| `path_points` | 0+ | 2 | weapon: points for a sure pick |
| `rest_primogem_chance` | % | 50 | Won nothing: chance for Primogems |
| `rest_primogems` | whole number | 1 | How many |

**`odds` of constellation**

| Field | Value | Default | |
|---|---|---|---|
| `win` | % | 5 | Chance to win |
| `win_step` | % | 0.5 | Added per empty pull |
| `win_max_bonus` | % | 5 | Most that is added |
| `stella` | % | 10 | A win is a Stella (else a 3-star weapon) |
| `stella_step` | % | 0.5 | Added per weapon win |
| `stella_max_bonus` | % | 20 | Most that is added |
| `focus_chance` | % | 50 | The Stella is a featured one |
| `empty_primogems` | whole number | 1 | Primogems for an empty pull |

**`rewards` (Primogems)**

| Field | Value | Default | |
|---|---|---|---|
| `five_new` | whole number | 0 | New 5-star |
| `five_duplicate` | whole number | 50 | 5-star you own |
| `five_maxed` | whole number | 100 | 5-star at C6 |
| `four_new` | whole number | 2 | New 4-star |
| `four_duplicate` | whole number | 10 | 4-star you own |
| `four_maxed` | whole number | 20 | 4-star at C6 |
| `stella_maxed` | whole number | 100 | constellation: Stella of a C6 character |

## Domain file
`data/<ns>/fulkor_lib/domain/<name>.json`

Positions are `[x, y, z]` **inside the room**, counted from its corner. Times are in ticks unless it says otherwise.

**Domain**

| Field | Value | Default | |
|---|---|---|---|
| `name` | text | the file name | Shown name |
| `enabled` | true / false | true | false = can't be started |
| `rooms` | `{ "arena": structure id }` or `{ "arena": { "structure", "offset" } }` | **required** | The rooms. `offset` places one by hand |
| `floors` | list of floors, below | **required** | Played in order |
| `counters` | `{ "id": counter, below }` | {} | Things to count |
| `adventure_mode` | true / false | true | Players can't break blocks |
| `enter_sound` | sound id | fulkor_lib:domain.enter | Played when you go in |
| `start_delay` | ticks | 100 | Countdown before the first floor |
| `return_delay` | ticks | 100 | Wait before going back |
| `on_death` | `player` `party` `lives` | player | Who is out |
| `lives` | 1+ | 3 | With `lives` |
| `on_logout` | `out` `rejoin` | out | rejoin = may come back |
| `rejoin_time` | ticks, 20+ | 1200 | For this long |
| `spectate` | true / false | false | Out = watch until the end |
| `entry` | object, below | free | Cost, requirements, limits |
| `reward` | object, below | none | Rewards |
| `actions` | object, below | none | Things that run |
| `rules` | object, below | none | Time, weather, banned items |
| `scaling` | list, below | [] | Stronger enemies per player |
| `levels` | list, below | [] | Difficulty levels |

**`entry`**

| Field | Value | Default | |
|---|---|---|---|
| `cost` | list of `{ "currency": "primogem" / "wish", "amount": 1 }` or `{ "item", "count": 1 }` | [] | Each player pays |
| `pay` | `enter` `clear` | enter | When |
| `refund_on_fail` | true / false | false | Back if the run fails |
| `limit` | object, below | no limit | How often |
| `open` | `{ "days": [], "from": "00:00", "to": "00:00" }` | always | Server clock |
| `requires` | object, below | nothing | Who may enter |

**`entry` > `requires`**

| Field | Value | Default | |
|---|---|---|---|
| `genshin_only` | true / false | false | Genshin characters only |
| `origins` | list of origin ids | any | One of these |
| `exclude_origins` | list of origin ids | [] | None of these |
| `party_size` | `{ "min": 1, "max": 0 }` | any | max 0 = no limit |
| `condition` | entity condition | none | Each player |
| `cleared` | list of domain ids | [] | Cleared these first (`id/level` for a level) |
| `on_fail` | `block` `skip` | block | skip = only that player stays out |
| `message` | text | a default one | When refused |
| `messages` | `genshin_only` `origins` `exclude_origins` `condition` `cleared` `limit` `cost` `closed` -> text | {} | One per reason |

**`limit` (entry and reward)**

| Field | Value | Default | |
|---|---|---|---|
| `count` | 0+ | 1 | Times |
| `reset` | `minecraft_day` `real_time` `weekly` `cooldown` | minecraft_day | When it resets |
| `time` | "HH:MM" | "04:00" | real_time and weekly: server clock |
| `day` | `monday` to `sunday` | monday | weekly |
| `cooldown` | ticks | 0 | cooldown: how long |
| `per` | `player` `party` | player | party = one shared count |

**One floor or event**

| Field | Value | Default | |
|---|---|---|---|
| `name` | text | none | Shown name |
| `room` | room name | the first room | Where |
| `spawn` | [x, y, z] | **required** | Where players appear |
| `yaw` | degrees | 0 | Looking where |
| `time_limit` | ticks | 0 | 0 = none |
| `start_delay` | ticks | 0 | Countdown (events) |
| `freeze_countdown` | true / false | false | Nobody can move during it |
| `objectives` | list, below | [] | What to do |
| `complete` | `all` `any` | all | How many objectives are needed |
| `on_fail` | `party` `player` `none` | party | Time is up: who fails |
| `on_death` | `player` `party` `lives` | the domain's | Here |
| `fall` | `{ "below": -5, "mode": "floor_start" }` | none | Falling below that height. Modes: `checkpoint` `floor_start` `fail` |
| `checkpoints` | list of `{ "from", "to", "spawn" }` | [] | Area, and where you come back |
| `give` | list of items | [] | Handed out, taken back after |
| `choice` | object, below | none | A choose-your-reward screen when it is cleared; the run waits |
| `player_powers` | list of power ids | [] | Players have them here |
| `spawn_points` | list of [x, y, z] | [] | For `at`. Needed with waves |
| `waves` | list of waves, below | [] | Enemies |
| `wave_sets` | list of `{ "name", "weight": 1, "modifiers": [], "waves" }` | [] | One is picked. Instead of `waves` |
| `wave_delay` | ticks | 60 | Between waves |
| `events` | object, below (floors only) | none | Events in between |
| `actions` | object, below | none | Things that run |
| `rules` | object, below | the domain's | Time, weather, banned items |

**`events`**

| Field | Value | Default | |
|---|---|---|---|
| `pool` | list of events | **required** | Same fields as a floor |
| `after_waves` | list of numbers | [] | After which waves. Needed without `count` |
| `count` | 0+ | 0 | That many in a row, without waves |
| `repeat` | true / false | false | The same one may come again |
| `max_repeat` | 1+ | 1 | With `count`: most times each |
| `always` | list of event names | [] | With `count`: these always come |

**Objectives (every one also takes `"optional": false`)**

| Field | Value | Default | |
|---|---|---|---|
| `type` | `kill` `counter` `area` `survive` `copy_build` `race` | **required** | What to do |
| `count` | 1+ | 1 | kill: how many |
| `entity` | entity id / #tag, list | any | kill: which |
| `scope` | `party` `player` | party | kill, counter: together, or each |
| `counter` | counter id | **required** for counter | Which counter |
| `target` | number | 1 | counter: reach this |
| `from` | [x, y, z] | **required** for area, race | One corner |
| `to` | [x, y, z] | **required** for area, race | The other corner |
| `who` | `any` `all` `each` | any | area: one, everyone at once, everyone once |
| `time` | ticks | 600 | survive: how long |
| `rewards` | list of `{ "top": 1, "drops" }` | [] | race: for the first ones |
| `display` | [x, y, z] | **required** for copy_build | Where the picture is |
| `canvas` | [x, y, z] | **required** for copy_build | Where they build |
| `facing` | `north` `south` `east` `west` | north | copy_build: which way it faces |
| `drawings` | list of `{ "name": "Drawing", "rows", "palette" }` | **required** for copy_build | Up to 5 x 5. One is picked |
| `accuracy` | 0 to 1 | 1 | copy_build: 1 = exact |
| `canvas_block` | block id | minecraft:white_concrete | copy_build: the wall |

**One wave**

| Field | Value | Default | |
|---|---|---|---|
| `name` | text | none | Shown name |
| `spawns` | list, below | [] | Enemies |
| `modifiers` | list, below | [] | For this wave (players by default) |
| `random_modifiers` | `{ "pick": 1, "pool": [] }` | none | Some of these at random |
| `scatter` | list of [x, y, z] | [] | Throws enemies to these spots |
| `timers` | list of `{ "every", "first", "scatter", "spawns", "actions" }` | [] | Again and again. `first` = `every` by default |
| `actions` | object, below | none | Things that run |
| `choice` | object, below | none | A choose-your-reward screen when it is cleared; the run waits |

**One spawn**

| Field | Value | Default | |
|---|---|---|---|
| `entity` | entity id | **required** | Which enemy |
| `count` | 1 to 64 | 1 | How many |
| `at` | list of numbers | spread out | Which `spawn_points` (from 0) |
| `equipment` | `{ "mainhand": item, "head": item }` | {} | What it wears |
| `nbt` | text or object | none | Extra data |
| `attributes` | list of modifiers | [] | Stats |
| `powers` | list of power ids | [] | Powers |
| `drops` | true / false | false | Drops its normal loot |
| `boss` | true or `{ "name", "color": "red" }` | none | Boss bar. `pink` `blue` `red` `green` `yellow` `purple` `white` |
| `scaling` | list, below | [] | Stronger per player |
| `per_player` | true / false | false | `count` for each player |
| `split` | true / false | false | `count` shared out between the players |
| `bound_tag` | text | domain_bound_{n} | per_player / split: tag of the enemy and its player |
| `counts` | true / false | true | Must die to clear the wave |
| `ride` | true / false | false | Its player rides it |
| `on_spawn` | list of actions | [] | On each one |
| `solo_count` | -1 to 64 | -1 | Count with one player. -1 = `count` |
| `on_player` | true / false | false | Appears on its player |
| `above` | blocks | 0 | That high above |
| `area` | `{ "from", "to" }` | none | Random spots in there |
| `on_hurt` | `{ "cooldown": 200, "scatter", "spawns", "actions" }` | none | When it's hurt |
| `anchored` | true / false | false | Can't be pushed away |

**One modifier**

| Field | Value | Default | |
|---|---|---|---|
| `target` | `players` `enemies` | players (in spawns, wave sets, levels: enemies) | Who |
| `attribute` | Fulkor stat or attribute id | **required**, or `damage_taken` | Which stat |
| `amount` | number | 0 | How much |
| `operation` | `flat` `percent` `multiply_total` | flat | How |
| `elements` | `party` | none | Once per element in the team, with `{element}` in `attribute` |
| `damage_taken` | number | **required**, or `attribute` | Enemies: -0.8 = 80% less |
| `kinds` | `direct` `amplifying` `catalyze` `transformative` `reactions`, list | reactions | With `damage_taken`: which damage |

**One scaling**

| Field | Value | Default | |
|---|---|---|---|
| `per` | `player` `character` `own_character` | player | Per player, per team character of everyone, or of its own player |
| `after` | 0+ | 1 | Not for the first this many |
| `attribute` | `health` `damage` `count`, a stat or attribute id | **required** | What grows |
| `amount` | number | 0 | 0.1 = 10% each |
| `stack` | `add` `multiply` | add | How they add up |

**One counter**

| Field | Value | Default | |
|---|---|---|---|
| `trigger` | `damage_dealt` `damage_taken` `hits` `genshin_damage` `healing_done` `shielding_done` `kills` `deaths` `reactions` `item_pickup` `block_break` `block_place` | **required** | What is counted |
| `element` | element, list | any | Only these |
| `category` | category, list | any | Only these |
| `reaction` | reaction, list | any | Only these |
| `entity` | entity id / #tag, list | any | Only these |
| `item` | item id / #tag, list | any | Only these |
| `block` | block id / #tag, list | any | Only these |
| `count` | `amount` `events` | amount for damage, healing, shields and pickups; else events | Add the number, or 1 each time |

**`actions` (floor, wave and domain)**

| Field | Value | Default | |
|---|---|---|---|
| `start` | list of actions | [] | When it starts |
| `clear` | list of actions | [] | When it's cleared |
| `fail` | list of actions | [] | When it fails |

**One action**

| Field | Value | Default | |
|---|---|---|---|
| `command` | text, list | **required**, or `entity_action` | Commands |
| `as` | `players` `server` | players | Who runs the command |
| `entity_action` | entity action | none | On each player (in `on_spawn`: on the enemy, commands too) |

**`rules`**

| Field | Value | Default | |
|---|---|---|---|
| `time` | 0 to 23999, or `day` `noon` `sunset` `night` `midnight` `sunrise` | normal | Only looks |
| `weather` | `clear` `rain` `thunder` | normal | Only looks |
| `banned_items` | item id / #tag, list | [] | Can't be used |

**`reward`**

| Field | Value | Default | |
|---|---|---|---|
| `rolls` | `per_player` `shared` | per_player | Own drops, or shared out |
| `limit` | object, above | no limit | How often you get them |
| `drops` | list of drops, below | [] | Always |
| `tiers` | list of `{ "name", "requires": [], "drops" }` | [] | Better play, better drops |
| `tier_mode` | `best` `all` | best | The best one reached, or all reached |
| `first_clear` | list of drops | [] | Only the first time |
| `choice` | object, below | none | A choose-your-reward screen on top of the drops; the return home waits |

**`choice` (reward, floor, event, wave)**

| Field | Value | Default | |
|---|---|---|---|
| `title` | text | Choose your reward | The screen's title |
| `show` | 1+ | 3 | Options each player sees (shared: at least players x pick) |
| `pick` | 1+ | 1 | How many each player takes |
| `mode` | `separate` `shared` | separate | Own roll each, or one pool (first click wins, taken cards greyed) |
| `repeats` | true / false | false | The same option may show more than once |
| `leftovers` | `none` `others` `random` | none | shared: untaken cards go to nobody, can be taken as extras, or are handed out at the end |
| `split` | `random` `even` | random | leftovers random: anyone may get several, or dealt in turns |
| `time` | seconds, 1+ | 100 | Running out = empty picks filled at random. Over 12 options: smaller cards; more than fit: it scrolls |
| `options` | list of drops, below | **required** | Each drop also takes `weight` (1), `guaranteed` (false), `name` (text) and `icon` (item) |

**`tiers` > `requires`**

| Field | Value | Default | |
|---|---|---|---|
| `stat` | `kills` `deaths` `time_left` `time_taken` (seconds) `floors_cleared` `objectives_done` or a counter id | **required** | What is checked |
| `scope` | `party` `player` | party | Together, or each |
| `at_least` | number | no limit | Minimum |
| `at_most` | number | no limit | Maximum |

**One drop (every one also takes `"chance": 1`)**

| Field | Value | Default | |
|---|---|---|---|
| `type` | `item` `loot_table` `command` `experience` `artifact` `pick` `nothing` | item | What it is |
| `item` | item id or object | **required** for item | Which item |
| `count` | 1+ | 1 | item, artifact: how many. pick: how many are picked |
| `loot_table` | loot table id | **required** for loot_table | Which table |
| `command` | text, list | **required** for command | Runs as the player |
| `amount` | 0+ | 0 | experience: points |
| `sets` | list of set ids, or `"all"` | **required** for artifact, or `same_set_as` | Which sets (`set` works too) |
| `exclude_sets` | list of set ids | [] | Not these |
| `piece` | `flower` `plume` `sands` `goblet` `circlet` | random | Which piece |
| `id` | text | none | A name for `same_set_as` |
| `same_set_as` | text | none | The same set as that drop |
| `other_piece` | true / false | false | But another piece |
| `from` | list of drops, each with `"weight": 1` | **required** for pick | What to pick from |

**One of `levels`**

| Field | Value | Default | |
|---|---|---|---|
| `id` | text | 1, 2, 3... | Its id |
| `name` | text | "Level &lt;id&gt;" | Shown name |
| `entry` | object | the domain's | Its own entry |
| `reward` | object | the domain's | Its own reward |
| `enemy_modifiers` | list of modifiers | [] | Enemies here |
| `scaling` | list | [] | Extra scaling |

## Client settings file

**`config/fulkor_lib-client.json` (each player's own; the in-game settings screen writes it: Mod Menu on Fabric, Config in the NeoForge mods list)**

| Field | Value | Default | |
|---|---|---|---|
| `enabled` | true / false | true | Skill and Burst circles |
| `scale` | 0.5 to 4 | 1 | Their size |
| `marginRight` | 0 to 200 GUI pixels | 20 | From the right edge |
| `marginBottom` | 0 to 200 GUI pixels | 20 | From the bottom edge |
| `decimalsUnderTen` | true / false | true | Tenths of a second (4.3) under 10 s |
| `memospriteHud` | `top` `left` `right` `off` | top | Where the memosprite circles go (above the hearts, beside the hotbar) |
| `memospriteScale` | 0.5 to 4 | 1 | Their size |
| `memospriteOffsetX / memospriteOffsetY` | -100 to 100 | 0 | Move them (right / up = positive) |
| `teamHud` | true / false | true | The team list |
| `teamHudScale` | 0.5 to 4 | 1 | Its size |
| `teamHudOffsetX / teamHudOffsetY` | -100 to 100 | 0 | Move it |
| `teamHudStyle` | `genshin` `classic` | genshin | Its look |
| `teamHudSmallOffField` | true / false | true | Genshin style: off-field portraits smaller |
| `teamHudNameWidth` | 0.5 to 3 | 1 | Name field width (1 = 64 px) |
| `teamHudNameShrink` | true / false | true | Long names shrink to fit |
| `teamHudNameTwoLines` | true / false | false | Long names go onto a second line |
| `teamHudSwapText` | true / false | true | The "Swap: 1-4" text and its bar |
| `teamHudLockText` | true / false | true | The "Swap locked" text (its bar stays) |
| `teamPickerCountdownText` | `both` `hud` `team` `none` | both | Where the team picker countdown text shows |
| `dewHud` | `team` `crosshair` `off` | team | The Verdant Dew moons: under the team list (no team HUD = by the crosshair), by the crosshair, or hidden |
| `dewHudScale` | 0.5 to 4 | 1 | Their size |
| `dewHudOffsetX / dewHudOffsetY` | -100 to 100 | 0 | Move them |
| `artifactStatsOnHover` | true / false | true | Artifact menu: a character's icon lists its row's stats on hover |
| `bondOfLifeNumber` | true / false | true | The Bond of Life number left of the hearts |
| `reactionText` | `all` `mine` `off` | all | Floating reaction names (mine = yours and your memosprites') |
| `reactionTextScale` | 0.5 to 3 | 1 | Size of reaction names and damage numbers |
| `damageNumbers` | `all` `mine` `off` | all | Floating damage and heal numbers |
| `damageNumbersOn` | `all` `mobs` `players` | all | Over which entities |
