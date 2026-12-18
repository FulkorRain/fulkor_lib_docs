# Core: origin, condition, damage

## 1. Requirements

Minecraft 1.21.1, on Fabric or NeoForge (the same mod file features on both).

### Required

| Mod | Version | Side | What it's for |
|---|---|---|---|
| Fabric Loader + Fabric API (Fabric) | Loader 0.20.1+, any Fabric API for 1.21.1 | both | The loader. |
| NeoForge (NeoForge) | 21.1.265+ | both | The loader. |
| Apoli (0vergrown's) | 1.132+ | both | Every power type, action, condition and field on this page is an Apoli type. Without Apoli, Fulkor Lib still loads, but none of them exist; only the commands (section 9) and the data files work. |
| Origins (0vergrown's) | 1.52+ | both | Characters are origins. Teams, the team picker, The Descender, origin / party checks and the wish banners' characters all read Origins' data. |

Versions tested: Apoli 1.139 + Origins 1.53 (Fabric and NeoForge), Apoli 1.150.1 + Origins 1.55 (Fabric).

### Optional (recommended)

All of these are client-side extras: the server doesn't need them, and players without them can still join and
play; they just miss what the mod adds through them.

| Mod | Version | What it adds | Without it |
|---|---|---|---|
| GeckoLib | 4.9+ | Memosprite models and animations (section 25). | Memosprites are invisible (they still work). |
| AAA Particles (ChloePrime) | 2.2.3 | Effekseer effects: `play_effect`, `stop_effect`, `trigger_effect`, `set_effect_params` (section 17), and the effects of other features that use them (e.g. `projectile_rain`'s `impact_effect`). | Those effects simply don't play. |
| Mod Menu (Fabric only) | 11.0.5+ | A settings button for Fulkor Lib in the mods list (section 10). On NeoForge the mods list has a Config button already, no extra mod needed. | Change the options in `config/fulkor_lib-client.json` instead. |

A server should install the same mods as its players where it matters (Apoli and Origins on both sides). GeckoLib,
AAA Particles and Mod Menu can be on the server too; they do nothing there.

### Known clashes (not fully tested)

| Mod | Possible issue |
|---|---|
| Iris / OptiFine shaderpacks | `fulkor_lib:screen_color` (the "keep only some colors" screen look) is a post shader; a shaderpack may hide or fight it. |
| Sound Physics Remastered | `fulkor_lib:sound_filter` and Sound Physics both change sounds through OpenAL filters; they may override each other. |

---

## 2. Power: `fulkor_lib:genshin_info`

Describes what the origin is. It does nothing by itself: it is information that the condition (section 3),
the damage action (section 4) and the HUD (section 5) read. Give each Genshin origin one.

```json
{
  "type": "fulkor_lib:genshin_info",
  "character": "raiden_shogun",
  "element": "electro",
  "weapon": "polearm"
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `character` | string | no | none | The character's name, used to find their assets (HUD icons). See [section 6](hud.md#6-character-icons). |
| `element` | string | no | none | The origin's element. Colors the burst circle and is the default element of `genshin_damage`. One of the elements in [section 7](elements.md#7-elements-gauge-and-reactions). |
| `weapon` | string | no | none | The weapon type: `sword`, `claymore`, `polearm`, `catalyst` or `bow`. The character can't use or hit with weapons of the other types (see [Weapons](items-sounds.md#weapons) and [Weapon types](items-sounds.md#weapon-types) in section 23). |
| `rarity` | `default`, `4` or `5` | no | `default` | Teams: `default` = always free in the team picker; `4` / `5` (stars) = locked until the player owns the character (see "Owning characters" in [section 26](teams.md#26-teams-experimental)). A number or a string. |
| `portrait` | id | no | the character's own `portrait.png` | A picture of the character for the team screens, instead of the origin's item icon: the id of a texture under `textures/gui/` (no `.png`). See [Portraits](hud.md#portraits) in section 6. |

Notes:

- All fields are optional; an empty genshin_info still marks the entity as a Genshin origin for the condition.
- The usual Apoli power fields (`name`, `description`, `hidden`, `condition`...) work as on any power.
- If an entity has several genshin_info powers, the first active one counts.

---

## 3. Condition: `fulkor_lib:genshin_info`

An entity condition. True when the entity has a genshin_info power and every field you give matches it.
Fields you leave out don't matter. Matching ignores upper/lower case.

```json
{ "type": "fulkor_lib:genshin_info", "element": "electro" }
```

| Field | Type | Required | Description |
|---|---|---|---|
| `character` | string | no | The entity's genshin_info `character` must be this. |
| `element` | string | no | The entity's genshin_info `element` must be this. |
| `weapon` | string | no | The entity's genshin_info `weapon` must be this. |

Examples:

| Condition | True when |
|---|---|
| `{ "type": "fulkor_lib:genshin_info" }` | the entity is a Genshin origin (has any genshin_info) |
| `{ "type": "fulkor_lib:genshin_info", "element": "electro" }` | it is an Electro origin |
| `{ "type": "fulkor_lib:genshin_info", "weapon": "polearm" }` | it uses a polearm |
| `{ "type": "fulkor_lib:genshin_info", "character": "raiden_shogun" }` | it is Raiden Shogun |
| `{ "type": "fulkor_lib:genshin_info", "element": "electro", "weapon": "polearm" }` | Electro and polearm |

An entity without a genshin_info power never matches, whatever the fields. A field the condition gives but the
origin doesn't have (e.g. the condition asks for `weapon` and the origin has no weapon) doesn't match either.

To check for "not electro", wrap it in Apoli's `apoli:not` (or use `"inverted": true` where Apoli supports it).

---

## 4. Action: `fulkor_lib:genshin_damage`

A Genshin elemental hit. It is the same hit as everywhere else in the mod: the target's aura decides the reaction,
damage bonuses apply (Vaporize, Melt, Aggravate, Spread, Shatter, Superconduct...), shields absorb it, and the element
is applied to the aura afterwards.

It exists as both an entity action and a bi-entity action (same id, same fields):

```json
{
  "type": "fulkor_lib:genshin_damage",
  "element": "electro",
  "amount": 4,
  "gauge": 1,
  "apply_element": true,
  "category": "skill",
  "scaling": { "atk": 1.0 }
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `amount` | number or expression | yes | | The base damage, before reaction bonuses. A number (`4`) or an Apoli expression string. Below 0 counts as 0. |
| `element` | string | no | the user's genshin_info `element` (a memosprite without its own: its memomaster's) | The element of the hit (see [section 7](elements.md#7-elements-gauge-and-reactions)), or `physical`: no aura and no reaction, but physical DMG bonus / physical RES and the category bonuses apply (like a sword hit). |
| `gauge` | number, 0 to 10 | no | `1` | How much element the hit applies (aura strength and duration). Rounded to one decimal. |
| `apply_element` | boolean | no | `true` | `false` = plain elemental damage: no aura, no reaction, no damage bonus from reactions. |
| `scaling` | object | no | none | Adds % of the user's stats to `amount` before everything else: keys `atk`, `def`, `hp`, `elemental_mastery` (or `em`), values as fractions (`1.0` = 100%): a number or an Apoli expression, read on the user at the moment of the hit (`"atk": "0.5 + 0.1 * genshin_constellation"`). Amount 2 + 100% of 8 ATK = 10. See [section 12](stats-artifacts.md#12-stats). |
| `category` | string | no | `none` | What kind of attack this is, so the matching damage bonuses apply: `normal_attack`, `charged_attack`, `plunging_attack`, `skill`, `burst` or `none`. |
| `bientity_action` | bi-entity action | no | none | Runs after the hit landed (or a shield soaked it). Actor = the user, target = the one hit. Not run when nothing was dealt. |
| `invulnerability_frames` | string | no | `default` | `default`: blocked by the target's invulnerability frames like any hit. `ignore`: lands even during frames and leaves the target's frames as they were, so the next hit is not affected. `ignore_default`: lands even during frames and then starts fresh frames like a normal hit. |
| `stats_from` | string | no | `owner` | Teams (experimental): for a hit from a benched character's power, `owner` uses that character's bench stats (and its element when `element` is missing), `active` the on-field character's. See [Teams](teams.md#26-teams-experimental). |

**Invulnerability frames**: after a hit, an entity ignores further hits for half a second unless they deal more
damage (then only the difference counts). A `genshin_damage` in the same moment as a melee hit is usually blocked by
that. `ignore` lets it through without changing the frames; `ignore_default` lets it through and starts new frames,
so a hit right after it may be blocked. Reaction damage always ignores the frames.

**Categories**: every melee hit a player does (sword, axe, any weapon, fist) automatically counts as a
`normal_attack`. Right now the category matters for Superconduct (+15% on normal and charged attacks); the skill,
burst, normal and charged attack damage bonus stats will use it too.

**Who hits whom**

| Used as | Attacker | Target | `amount` evaluated for | Default element from |
|---|---|---|---|---|
| bi-entity action | the actor | the target | the actor | the actor's genshin_info |
| entity action | nobody | the entity | the entity | the entity's genshin_info |

The attacker gets the credit: Crystallize crystals can only be picked up by them, and Bloom's Dendro Cores count
toward their core limit.

**Special targets**

- A Dendro Core (the entity Bloom leaves behind): electro = Hyperbloom, pyro = Burgeon; other elements do nothing.
  Only with `apply_element: true`.
- Non-living entities other than Dendro Cores are skipped.

**When nothing happens**

- No `element` and the user has no genshin_info element: nothing is dealt, and the log warns once.
- An unknown element (a typo): nothing is dealt, and the log warns once with the list of known elements.
- The hit is soaked by a shield: no damage, but the element still applies and can react.

**Typical use**: inside `apoli:area_of_effect`, `apoli:raycast`, `action_on_hit` etc.:
```json
{
  "type": "apoli:area_of_effect",
  "radius": 6,
  "shape": "sphere",
  "bientity_action": { "type": "fulkor_lib:genshin_damage", "amount": 3, "gauge": 1 }
}
```

---
