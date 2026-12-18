# HUD and character icons

## 5. Field: `"genshin_hud"`

Not a type, but an extra field you add to an Apoli power to put it on the Genshin ability HUD: two circles in
the bottom-right corner, a smaller skill circle and a bigger burst circle. Apoli ignores the field, so the
power keeps working exactly as before; Fulkor Lib reads it.

```json
{ "type": "apoli:active_self", "cooldown": 200, "genshin_hud": "skill", ... }
{ "type": "apoli:active_self", "cooldown": 400, "genshin_hud": "burst", ... }
{ "type": "apoli:resource", "min": 0, "max": 80, "genshin_hud": "burst_energy" }
```

| Value | Use on | What the HUD does |
|---|---|---|
| `"skill"` | a power with a cooldown (`apoli:active_self`...) | The skill circle follows that cooldown. |
| `"burst"` | a power with a cooldown | The burst circle follows that cooldown. |
| `"burst_energy"` | an `apoli:resource` | The burst circle fills with energy: resource value / its `max`. |
| `false` or left out | | Nothing: Apoli shows the power as normal. |

**What the circles show**

Each circle has three layers, like Genshin's: a thin border (always the same), a slightly darker band just
inside it, and the inner disc with the icon. Four small notches sit on the border at the diagonals (diamonds on the
burst circle, gone once it is full; faint ticks on the skill circle).

| State | Look |
|---|---|
| Cooling down | The band is the timer: it starts fully lit and drains toward 12 o'clock as the cooldown runs out (cream on the skill, light grey on the burst). The icon is faded and the seconds left are in the middle (one decimal under 10 s). |
| Charging energy (burst with `burst_energy`, off cooldown, not full) | The element's burst colour fills the whole circle from the bottom up; the icon is faded. |
| Ready | A short flash. Skill: the thin border and the icon at full strength. Burst: solid burst colour, the band and border merged into one thick bright rim, the icon exactly as drawn (white). |

- **Skill circle**: always white. Burst circle: the element's burst colour (from genshin_info), its own palette
  measured from Genshin's Burst buttons, a bit deeper than the aura colours: Electro `#9A66E8`, Pyro `#DA5A40`,
  Hydro `#2187FA`, Anemo `#45CB9B`, Geo `#FEB447`, Cryo `#74D2D6`, Dendro `#8ED84A` (each with a brighter rim).
- **Swapping** (teams) to a character whose Burst is already ready plays the ready flash again.
- **Icons**: from genshin_info's `character` ([section 6](#6-character-icons)). No character = circles without icons.
- **The burst is ready** only when it is off cooldown and (if it has `burst_energy`) full.
- **Apoli's own HUD bar** for these powers is hidden, even if the power has a `hud_render`.
- **The circle appears** while the player has the power, and disappears when they lose it (e.g. changing origin).
- Works on sub-powers of `apoli:multiple` too.
- Only one power drives each role: if a player has two `"skill"` powers, the first one (by id) is used.
- Any other value (e.g. `"ultimate"` or `true`) is ignored with a warning in the log.

> `"genshin_hud"` only says which circle the power drives. The burst needing full energy to be usable is your
> power's job: give the burst power a `condition` on the resource (see the example in section 8).

---

### Energy: give it, check it, read it

A character's energy is the resource with `"genshin_hud": "burst_energy"` (the one its burst circle fills with),
whatever it's called. So a power can give or read anyone's energy without knowing their resource id: Fulkor Lib
finds it. Someone without such a resource has no energy (the action does nothing, the condition is false).

**Action `fulkor_lib:modify_energy`** (entity and bi-entity)
```json
{ "type": "fulkor_lib:modify_energy", "amount": 6, "mode": "particles", "count": 3 }
```

| Field | Default | Description |
|---|---|---|
| `amount` | (required) | Number or Apoli expression (read on the one acting). With `add`, negative = take energy away. |
| `operation` | `add` | `add` or `set`. `set` is always instant and never scaled. |
| `mode` | `instant` | `instant` = added right away, like a normal resource change. `particles` = energy particles (below). |
| `count` | `1` | Particles only, 1 to 20: how many particles share the `amount` (6 with 3 = three particles of 2). |
| `element` | the receiver's element (white if none) | Particles only: `white`, `pyro`, `hydro`, `electro`, `cryo`, `anemo`, `geo` or `dendro`. |
| `delay` | `20` | Particles only, 0 to 1200 ticks: how long they wait where they appeared before they start flying to the receiver (20 = 1 second). |
| `speed` | `1` | Particles only, 0.05 to 10: how fast they fly once they start. `1` = the flight takes half a second, `2` = twice as fast, `0.5` = half as fast. The distance doesn't change the time. |
| `scale_with_energy_recharge` | `true` | Gains are multiplied by the receiver's Energy Recharge (x (1 + `energy_recharge`): +60% ER = x1.6). Never scales a loss. |
| `receivers` | `team` | Teams (experimental, section 26): `team` = benched characters get energy too (instant: the full amount; particles: 20% each), `active` = only the character on field. No effect without a team. |
| `on` | `target` | Bi-entity only: whose energy changes (`target` or `actor`). |

**Energy particles** (`"mode": "particles"`): each particle appears somewhere within 5 blocks of the receiver (on the
ground or in the air) as dust in its element's color, waits (`delay`, 1 second by default), then flies to them (half a
second at `speed` 1, following them) and gives its share when it arrives:

| Particle | Restores |
|---|---|
| `white` | 100% of its share |
| The receiver's own element | 120% |
| Another element | 60% |

...then x (1 + Energy Recharge) if scaling is on. A particle whose receiver died, left or changed dimension is lost.
A negative `amount` never makes particles: it is an instant drain.

**Condition `fulkor_lib:energy`** (entity)
```json
{ "type": "fulkor_lib:energy", "comparison": ">=", "compare_to": 0.8, "of_max": true }
```

| Field | Default | Description |
|---|---|---|
| `compare_to` | (required) | Number or expression. |
| `comparison` | `>=` | `<`, `<=`, `>`, `>=`, `==` or `!=`. |
| `of_max` | `false` | `true` = compare energy / max (0 to 1), e.g. 0.8 = "at least 80% full". |

**Expression values** `genshin_energy` and `genshin_energy_max` (plus `actor_` / `target_` forms in bi-entity
expressions): the entity's energy and its maximum, 0 without energy. See [Expressions with Fulkor
Lib](#expressions-with-fulkor-lib).

**Example: give a party member energy when you hit them with your skill**
```json
{ "type": "fulkor_lib:modify_energy", "on": "target", "amount": 3, "mode": "particles", "count": 3, "element": "white" }
```

### Expressions with Fulkor Lib

Apoli expressions are math strings (`"2 + 0.5 * x"`) that many fields accept instead of a plain number. Fulkor
Lib adds its own values to them, and its own fields accept them too.

**Values Fulkor Lib adds** (usable in ANY Apoli expression, Apoli's own fields included):

| Value | What it is |
|---|---|
| `genshin_energy` | The entity's current energy (its `burst_energy` resource, whatever it's named). 0 without energy. |
| `genshin_energy_max` | That resource's maximum (each character can have a different one). 0 without energy. |
| `genshin_constellation` | The current character's constellation, 0 to 6 (see [Constellations](items-sounds.md#constellations-and-the-stella-fortuna)). |
| `actor_genshin_energy`, `target_genshin_energy` | Inside a bi-entity action or condition: the actor's / the target's energy (Apoli adds the `actor_` / `target_` forms by itself). Outside one they read the entity itself. |
| `actor_genshin_energy_max`, `target_genshin_energy_max` | The same for the maximum. |

**Reading Genshin stats** (Apoli's own `attribute[...]`): every stat in [Stats](stats-artifacts.md#12-stats) is a real attribute, so
`attribute[fulkor_lib:<stat>]` reads its current total, e.g. `attribute[fulkor_lib:atk]`,
`attribute[fulkor_lib:energy_recharge]` (0.6 = +60%), `attribute[fulkor_lib:elemental_mastery]`.

**Reading a resource by id** (Apoli's own `resource(...)`): `resource(my_pack:souls)`; in bi-entity expressions
`target_resource(my_pack:souls)` / `actor_resource(my_pack:souls)`. For energy prefer `genshin_energy`: it works for
every character without knowing their resource id.

**Fulkor Lib fields that take an expression:**

| Where | Field |
|---|---|
| `fulkor_lib:genshin_damage`, `genshin_heal`, `genshin_shield` | `amount`, each `scaling` value |
| `fulkor_lib:modify_attribute` | `amount` |
| `fulkor_lib:plunging_attack` | `direct_damage` / `landing_damage`: `amount`, each `scaling` value |
| `fulkor_lib:modify_energy` | `amount` (read on the one acting) |
| `fulkor_lib:energy` | `compare_to` |
| `fulkor_lib:affected_aura` | `compare_to` (the gauge) |
| Event power types (`action_on_reaction`, `action_when_damaged`...) | `compare_to`, `gauge_compare_to` |
| `fulkor_lib:quest_progress` (action) | a progress entry's `amount` and `set` |

**Examples**
```json
{ "type": "fulkor_lib:genshin_damage", "amount": "2 + 0.1 * genshin_energy" }
```
Hits harder the more energy you have (2 + 10% of your energy).
```json
{ "type": "fulkor_lib:modify_energy", "amount": "genshin_energy_max * 0.25", "scale_with_energy_recharge": false }
```
Refunds a quarter of your full energy, whatever your character's maximum is.
```json
{ "type": "apoli:if_else",
  "condition": { "type": "apoli:resource", "resource": "my_pack:souls", "comparison": ">=", "compare_to": 3 },
  "if_action": { "type": "fulkor_lib:modify_attribute", "attribute": "atk", "operation": "percent", "amount": "0.1 * resource(my_pack:souls)", "duration": 100, "id": "my_pack:soul_atk" } }
```
Converts stacks of another resource into a timed ATK% buff.
```json
{ "type": "fulkor_lib:modify_energy", "on": "target", "amount": "max(0, actor_genshin_energy - 30)" }
```
(Bi-entity.) Gives the target your energy above 30.

## 6. Character icons

genshin_info's `character` points at a folder of images:

```
"character": "raiden_shogun"
   -> assets/fulkor_lib/textures/gui/genshin/raiden_shogun/skill.png   (skill circle)
   -> assets/fulkor_lib/textures/gui/genshin/raiden_shogun/burst.png   (burst circle)
```

Adding a character = a new folder with their name and those two files.

**Using your own resource pack**: put a namespace and a colon in front of the name. Without one, the icons are looked
for in Fulkor Lib's own files.

```
"character": "my_pack:hu_tao"
   -> assets/my_pack/textures/gui/genshin/hu_tao/skill.png
   -> assets/my_pack/textures/gui/genshin/hu_tao/burst.png
```

**Image format**

- Square PNG, any size (128x128 recommended).
- **White on transparent**: the HUD tints it (white for the skill, the element color for the burst, grey while
  cooling down).
- No `.mcmeta` needed: the icons are always drawn smooth when scaled (an old `blur` `.mcmeta` does no harm).
- For clean edges, see [Clean edges on HUD pictures](#clean-edges-on-hud-pictures) below.

Names: lowercase letters, numbers, `_`, `-`, `.`, `/` only (Minecraft's resource id rules).

Included: `raiden_shogun`.

### Portraits

An origin's icon is an item, and Minecraft draws items as small, blocky 16x16 pictures. A portrait is a real
picture of the character that the team screens draw instead, smooth at any size:

- the team HUD (the round icons at the side of the screen),
- the team picker (the 4 slots and the big icon above the description),
- the artifact menu (the icon at the start of each character's row),
- the wish banner screen (focus choices, results and history).

Origins' own origin screen is not one of them: it always shows the origin's item icon.

**Where the picture comes from** (the first one that exists):

1. genshin_info's `portrait` field, if set: `"portrait": "my_pack:portraits/hu_tao"` means
   `assets/my_pack/textures/gui/portraits/hu_tao.png`.
2. The character's own folder, next to the skill and burst icons:
   `"character": "my_pack:hu_tao"` means `assets/my_pack/textures/gui/genshin/hu_tao/portrait.png`.
3. Neither file exists: the origin's item icon, as before.

So a portrait needs no setting at all: drop a `portrait.png` into the character's folder. Use the `portrait` field
only when the picture lives somewhere else, for example when several characters share one picture.

**Image format**

- Square PNG with a transparent background. 128x128 or 256x256 is plenty.
- Full color (it is not tinted like the skill and burst icons).
- Keep the face in the middle: the team HUD draws it inside a circle, so the corners may be hidden.
- No `.mcmeta` needed: portraits are always drawn smooth.

**Tutorial: give a character a portrait**

Say your origin is `my_pack:hu_tao` and its genshin_info has `"character": "my_pack:hu_tao"`.

1. Make the picture: a square PNG of Hu Tao's head, transparent background, 256x256.
2. In your resource pack, save it as:
   ```
   my_resource_pack/
     pack.mcmeta
     assets/my_pack/textures/gui/genshin/hu_tao/portrait.png
   ```
   (The same folder as her `skill.png` and `burst.png`, if she has them.)
3. Turn the resource pack on (or send it as the server's resource pack), then press F3+T in game if it was
   already on.
4. Open the team picker: Hu Tao's slot and her header show the portrait. Put her in your team and the team HUD shows
   it too.

The picture is found within a couple of seconds after F3+T; no restart or `/reload` needed.

**Variant: a picture somewhere else.** If the file is `assets/my_pack/textures/gui/portraits/hu_tao_v2.png`, add
the field to her genshin_info:
```json
{
  "type": "fulkor_lib:genshin_info",
  "character": "my_pack:hu_tao",
  "element": "pyro",
  "weapon": "polearm",
  "portrait": "my_pack:portraits/hu_tao_v2"
}
```
then `/reload` (the field is in the datapack, so it needs a reload; the picture itself only needs F3+T).

**For servers:** datapacks can't hold pictures, so the portrait goes in the resource pack that players get (the
server resource pack). Players without it simply see the origin's item icon.

### Clean edges on HUD pictures

Skill and burst icons, portraits and memosprite icons are all drawn smooth: when the picture is scaled to fit its
circle, neighbouring pixels are blended instead of turned into blocks. Smoothing can only blend what is in the file,
though, so a picture whose edges are already a staircase stays a (slightly softer) staircase. The rings, arcs and fills
around the pictures are drawn by the mod itself, with soft edges.

For a picture that looks clean in game:

- **Anti-aliased edges.** Along the outline, the pixels should be partly see-through, not only fully solid or fully
  empty. Most drawing programs do this by default (brush and shape smoothing, "anti-alias" on); pixel-art tools and
  the pencil tool usually don't.
- **Bigger than it is drawn.** 128x128 is a good size (256x256 for portraits). A small picture blown up looks blurry;
  a big one shrunk looks sharp.
- **Square, transparent background**, the subject in the middle: everything is drawn inside a circle.
- Pixel art on purpose: smoothing still blends it a little when it is scaled.

A quick check: zoom far into the picture in your editor. If the edge of a round shape shows hard steps with no
in-between pixels, it will look jagged in game too.

---
