# Effects, camera, poses and listening

## 17. Effects (Effekseer, through AAA Particles)

Real game-style effects made in Effekseer (a free VFX editor) and played by the AAA Particles mod. Only the
**players' games** need AAA Particles: Fulkor Lib sends its own message, so the server doesn't. Players without it
just don't see the effects; nothing breaks.

**Where effects go:** a resource pack, `assets/<namespace>/effeks/<name>.efkefc` with its textures next to it. The
effect's id is `<namespace>:<name>`. AAA Particles ships one test effect: `aaa_particles:debug`.

All four actions work as entity actions (on that entity) and bi-entity actions (on the target; add
`"on": "actor"` for the actor).

### `fulkor_lib:play_effect`
```json
{
  "type": "fulkor_lib:play_effect",
  "effect": "my_pack:raiden/charge",
  "name": "my_pack:charge",
  "follow": true,
  "head_space": false,
  "offset": [0, 1, 0],
  "rotation": [0, 0, 0],
  "scale": 1.5,
  "speed": 1,
  "params": { "0": 0.6 },
  "triggers": [0]
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `effect` | id, required | | Which effect: `<namespace>:<name>` = `assets/<namespace>/effeks/<name>.efkefc` |
| `name` | id | none | Gives this copy a name so `stop_effect`, `trigger_effect` and `set_effect_params` can find it later. Names belong to the entity it plays on (two players' `my_pack:charge` never clash). Playing the same name again restarts it |
| `on` | `target` / `actor` | `target` | Bi-entity only: which side it plays on |
| `follow` | boolean | `true` | `true`: sticks to the entity and moves with it. `false`: plays where the entity is now and stays there |
| `head_space` | boolean | `false` | With `follow`: also turns with where the entity looks (beams, slashes) |
| `offset` | `[x, y, z]` | `[0, 0, 0]` | Blocks. Following: in the entity's own space (z = in front). Not following: world directions |
| `rotation` | `[x, y, z]` | `[0, 0, 0]` | Turns the effect, in radians |
| `scale` | number | `1` | Size |
| `speed` | number | `1` | Playback speed |
| `params` | `{ "index": number }` | none | Effekseer dynamic inputs (slots 0-3). Only do something if the effect was made to read them (colour, size...) |
| `triggers` | number or list | none | Effekseer triggers sent right away |

### `fulkor_lib:stop_effect`
```json
{ "type": "fulkor_lib:stop_effect", "name": "my_pack:charge" }
```
Stops the named effect on that entity (`on` works here too).

### `fulkor_lib:trigger_effect`
```json
{ "type": "fulkor_lib:trigger_effect", "name": "my_pack:charge", "triggers": [1] }
```
Sends Effekseer triggers (e.g. "explode now", "go to the finishing part") to the named effect. The effect has to be
built with those triggers in Effekseer. `on` works here too.

### `fulkor_lib:set_effect_params`
```json
{ "type": "fulkor_lib:set_effect_params", "name": "my_pack:charge", "params": { "0": 1.0 } }
```
Changes the named effect's dynamic inputs while it plays (e.g. brighter as a charge builds up). `on` works here too.

**Example: a charge-up.** Key press: `play_effect` with `"name": "my_pack:charge"`. While holding:
`set_effect_params` to grow it. On release: `trigger_effect` (the burst part) or `stop_effect`.

Notes: effects play for players near the entity (the ones that can see it). Supported systems for AAA Particles:
Windows x64, Linux x64, Apple-Silicon Macs (others see nothing). Lower video settings can make AAA Particles pick a
lighter version of an effect, if the effect ships one.

---

## 18. Camera and poses

Plain actions: put them straight in an ability's actions, no extra power, nothing to turn off afterwards. Chain them
with `apoli:delay` to time things ("at tick 10, shake"). Only the players' games run them (Fulkor Lib's own
messages), so other mods' cameras keep working when nothing is playing.

All five work as entity actions (on that entity) and bi-entity actions (on the target; `"on": "actor"` for
the actor). Camera actions only do something on players. Time is always in ticks (20 = 1 second), angles in
**degrees**.

### `fulkor_lib:camera_shake`
```json
{ "type": "fulkor_lib:camera_shake", "strength": 3, "ticks": 10 }
```

| Field | Type | Default | Description |
|---|---|---|---|
| `strength` | number | `2` | Biggest tilt in degrees. 1-2 small hit, 3-5 big hit, 8+ earthquake |
| `ticks` | number | `10` | How long. Starts strong and dies down to nothing |
| `speed` | number | `1` | How fast it wobbles |

Several shakes add up, and they add on top of `play_camera`.

### `fulkor_lib:play_camera`
```json
{
  "type": "fulkor_lib:play_camera",
  "look": "at_self",
  "keyframes": [
    { "time": 0,  "back": 0, "up": 0,   "easing": "ease_out_cubic" },
    { "time": 10, "back": 5, "up": 2.5, "right": 1.5, "roll": 6, "fov": 1.15 },
    { "time": 30, "back": 5, "up": 2,   "easing": "ease_in_out_sine" },
    { "time": 40, "back": 0, "up": 0,   "right": 0, "roll": 0, "fov": 1 }
  ]
}
```
"At tick X, the camera is here"; the game slides between keyframes. It ends at the last keyframe, so end on all zeros
(and `fov` 1) unless you want it to snap back.

| Field | Type | Default | Description |
|---|---|---|---|
| `keyframes` | list, required | | See below |
| `look` | `view` / `at_self` / `fixed` | `view` | `view`: you still aim with the mouse. `at_self`: the camera turns to look at you. `fixed`: frozen in the direction you looked when it started |
| `follow` | boolean | `true` | `true`: moves with you. `false`: stays where it started |
| `collision` | boolean | `true` | Stops the camera in front of walls instead of going through them |

**Keyframe fields** (all optional except `time`; a keyframe only changes what it names):

| Field | Unit | Description |
|---|---|---|
| `time` | ticks | When |
| `back` / `up` / `right` | blocks | Camera position: behind you (negative = in front), up, to your right (negative = left). Turns with where you face |
| `pitch` / `yaw` / `roll` | degrees | Extra turn: up/down (negative = up), left/right, tilt |
| `fov` | multiplier | `1` = normal, `1.2` = wider, `0.8` = zoomed in |
| `easing` | name | How it slides to the NEXT keyframe. Default `linear` |

Easings (the same list as Apoli's own): `linear` (alias `none`), `step` (no slide, jumps; aliases `hold`,
`constant`), `catmullrom` (alias `smooth`: a smooth curve through the keyframes, using the keys around it; in a pose
fade it's linear), `smoothstep`, `smootherstep`, and `ease_in_` / `ease_out_` / `ease_in_out_` + `sine`, `quad`,
`cubic`, `quart`, `quint`, `expo`, `circ` (each one sharper than the last), `back` (overshoots a bit), `elastic`
(springs), `bounce`. `ease_in`, `ease_out`, `ease_in_out` = the `quad` ones. `ease_in_*` = slow then fast,
`ease_out_*` = fast then slow (feels snappy), `ease_in_out_*` = slow, fast, slow.

A new `play_camera` replaces the one playing.

### `fulkor_lib:stop_camera`
```json
{ "type": "fulkor_lib:stop_camera", "ticks": 5 }
```
Glides the camera back to normal over `ticks` (default 5, 0 = snap) and stops all shakes.

### `fulkor_lib:play_pose`
```json
{
  "type": "fulkor_lib:play_pose",
  "ticks": 30, "fade_in": 4, "fade_out": 6, "easing": "ease_out_back",
  "parts": {
    "right_arm": { "pitch": -170 },
    "left_arm":  { "pitch": -170 },
    "head":      { "pitch": -20 }
  }
}
```
A one-off body pose everyone sees: blends in, holds, blends back to the normal animation.

| Field | Type | Default | Description |
|---|---|---|---|
| `parts` | map, required | | `head`, `body`, `right_arm`, `left_arm`, `right_leg`, `left_leg` -> `{ "pitch", "yaw", "roll" }` in degrees (each optional) |
| `ticks` | number | `20` | Whole length, fades included |
| `fade_in` / `fade_out` | ticks | `3` / `5` | How long it takes to get into / out of the pose |
| `easing` | name | `ease_in_out_sine` | The fade curve (same names as above) |
| `additive` | boolean | `false` | `false`: the part goes TO that angle (replaces walking/swinging). `true`: adds the angle ON TOP of the normal animation |

**Angles cheat sheet** (arms): `pitch` -90 = pointing forward, -170 = straight up, 40 = back. `roll` 90 on
`right_arm` = out to the right side (use -90 for `left_arm`). Head: `pitch` -30 = looking up, `yaw` 45 = turned.

A new `play_pose` on the same entity replaces the one playing. Shows in third person (F5) and to other players;
the first-person hand isn't changed. Works on players and most humanoid mobs (zombie-type arms keep their own
animation).

### `fulkor_lib:stop_pose`
```json
{ "type": "fulkor_lib:stop_pose" }
```
Fades the pose out early (over its `fade_out`).

**Example: a burst with timing.**
```json
{ "type": "apoli:and", "actions": [
  { "type": "fulkor_lib:play_pose", "ticks": 30, "parts": { "right_arm": { "pitch": -170 } } },
  { "type": "fulkor_lib:play_camera", "look": "at_self", "keyframes": [
    { "time": 0, "back": 0, "easing": "ease_out_cubic" }, { "time": 10, "back": 5, "up": 2 },
    { "time": 30, "back": 5, "up": 2 }, { "time": 40, "back": 0, "up": 0 } ] },
  { "type": "apoli:delay", "ticks": 10, "action": { "type": "fulkor_lib:camera_shake", "strength": 4, "ticks": 12 } }
]}
```

### Power `fulkor_lib:screen_color`
Only the holder's own screen: everything turns gray except colors close to the kept ones (selective color, like a
"only red stays" scene). Fades in and out. Covers the world and your hand, not the HUD.
```json
{
  "type": "fulkor_lib:screen_color",
  "keep": [
    "#FF0000",
    { "color": "#B57EDC", "condition": { "type": "apoli:sneaking" } },
    { "color": "gold", "tolerance": 0.04 }
  ],
  "tolerance": 0.06,
  "strength": 1,
  "fade_in": 20,
  "fade_out": 20
}
```

| Field | Default | Description |
|---|---|---|
| `keep` | `["#FF0000"]` | Up to 99 colors that stay. Each is a color (`"#RRGGBB"` or a name: `red`, `gold`, `light_purple`...) or an object `{ "color", "tolerance", "condition" }`: its own tolerance, and an entity condition (checked on the holder) that turns just that color on and off, fading like the power. `[]` = plain black and white. |
| `tolerance` | `0.06` | 0 to 0.5: how close a hue must be to stay (for colors without their own). Raise it (0.1-0.15) if too little of the color survives; lower it if nearby colors sneak in. Gray, black and white never count as a color. |
| `strength` | `1` | 0 to 1: how gray everything else gets (0.5 = washed out). |
| `fade_in` / `fade_out` | `20` | Ticks to fade in when the power turns on (granted, or its `condition` starts passing) and out when it turns off. 0 = instant. |

Normal power fields work (`condition`...). Several active at once show together: every power's kept colors stay, and
the grayest `strength` wins. Works
with vanilla rendering and Sodium; shader packs (Iris / OptiFine) are untested.

### Power `fulkor_lib:sound_filter`
Only what the holder hears: muffled (like underwater), quieter or louder, deeper and slower. Fades in and out.
```json
{
  "type": "fulkor_lib:sound_filter",
  "low_pass": 0.08,
  "volume": 0.8,
  "pitch": 1,
  "categories": [],
  "sounds": [],
  "exclude": [],
  "fade_in": 20,
  "fade_out": 20
}
```

| Field | Default | Description |
|---|---|---|
| `low_pass` | `1` | 0 to 1: how much of the high sounds is left. 0.08 = underwater, 0.3 = through a wall, 1 = no filter. |
| `volume` | `1` | 0 to 4: loudness multiplier (0 = silent). |
| `pitch` | `1` | 0.5 to 2: pitch and speed multiplier (0.7 = deeper and slower, "heavy"). |
| `categories` | all | Only these sound categories (one or a list): `master`, `music`, `record` (jukeboxes), `weather`, `block`, `hostile`, `neutral`, `players` (sounds players make: steps, attacks, eating, getting hurt; the same name as Apoli's `play_sound`), `ambient`, `voice`. |
| `sounds` | all | Only these sound ids (one or a list), e.g. `minecraft:entity.generic.explode`. |
| `exclude` | none | Never these sound ids. |
| `fade_in` / `fade_out` | `20` | Ticks, as for `screen_color`. |

Several active at once stack (their effects multiply). Example: mute music and jukeboxes:
`{ "type": "fulkor_lib:sound_filter", "categories": ["music", "record"], "volume": 0 }`.

---

## 19. Listening: ability use and your own events

Powers that react to something the holder (or someone near them) does. Because they're ordinary powers, they work
wherever the power comes from: the origin itself, a weapon's power, or a buff another player gave with `apoli:grant_power`.

### `fulkor_lib:action_on_ability` (power type)
Runs when its holder uses their Elemental Skill or Burst.
```json
{
  "type": "fulkor_lib:action_on_ability",
  "ability": "burst",
  "entity_action": {
    "type": "fulkor_lib:modify_attribute", "attribute": "energy_recharge", "amount": 0.2, "duration": 200, "id": "my_pack:er_buff"
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `ability` | `skill`, `burst` or a list | both | Which one(s) to listen to |
| `power` | power id | none | Listen to this power instead (any Apoli power with a cooldown, e.g. a dash) |
| `entity_action` | entity action | none | Runs on the holder |
| `cooldown` | ticks | `0` | Can't run again for this long |

**How it knows:** the Skill / Burst are the holder's powers with `"genshin_hud": "skill"` / `"burst"`. Every tick
the server looks at their cooldowns; when one jumps back up, that power was just used, and the listening powers
run (same tick). So:

- the ability needs a cooldown (a cooldown of 0 can't be noticed);
- anything that restarts the cooldown counts as a use (e.g. `apoli:trigger_cooldown`);
- the action runs at the end of that tick, after the ability's own actions.

### `fulkor_lib:action_on_nearby_ability` (power type)
Runs when someone near the holder uses their Elemental Skill or Burst, or when a memosprite near them uses one of
its slots. For team effects: "when a party member uses their Burst, I get +20% ATK", "when my memosprite casts, heal
it", Elemental Resonance-like links.
```json
{
  "type": "fulkor_lib:action_on_nearby_ability",
  "ability": "burst",
  "who": "party",
  "range": 16,
  "user_condition": { "type": "fulkor_lib:genshin_info", "element": "electro" },
  "entity_action": {
    "type": "fulkor_lib:modify_attribute", "attribute": "atk", "amount": 0.2, "operation": "percent", "duration": 200,
    "id": "my_pack:electro_link"
  },
  "user_action": { "type": "apoli:heal", "amount": 2 },
  "cooldown": 100
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `ability` | one or a list: `skill`, `burst`, `both`, `memosprite_skill` | `both` | What counts. `skill` / `burst` = players' own Elemental Skill / Burst; `memosprite_skill` = a memosprite using any slot (narrow it with `slot`). `both` = skill + burst, not memosprite slots |
| `slot` | one slot or a list (`skill_1` ... `general_power`) | any | With `memosprite_skill`: only these slots |
| `who` | one or a list (any of them is enough) | `any` | Whose uses count: `any`, `players`, `memosprites`, `party` (players in the holder's party), `party_memosprites` (memosprites of the holder's party members, not the holder's own), `my_memosprites` (the holder's own memosprites). An empty list = `any` |
| `range` | number | `16` | Blocks between the holder and the one who used it. At most 25: a bigger range counts as 25 |
| `include_self` | boolean | `false` | The holder's own Skill / Burst counts too (whatever `who` says) |
| `user_condition` | entity condition | none | Checked on the one who used it (their element, character, health...) |
| `bientity_condition` | bi-entity condition | none | Actor = the holder, target = the one who used it |
| `entity_action` | entity action | none | Runs on the holder |
| `user_action` | entity action | none | Runs on the one who used it |
| `bientity_action` | bi-entity action | none | Actor = the holder, target = the one who used it (a beam, a pull, a shared buff...) |
| `cooldown` | ticks | `0` | Can't run again for this long |

**How it knows:**

- A player's Skill / Burst is noticed the same way as for `action_on_ability`: their powers with
  `"genshin_hud": "skill"` / `"burst"`, when the cooldown jumps back up. A power without `genshin_hud` isn't a Skill or
  Burst here.
- A memosprite's use is the same moment `memosprite_skill_use` is sent: a slot was used and at least one of its
  powers fired.
- At that moment the server looks once around the one who used it (25 blocks) for holders of this power, checks each
  one's fields in the order above, and runs its actions. Nothing runs between uses.

**Example: heal your own memosprite whenever it casts its second skill.**
```json
{
  "type": "fulkor_lib:action_on_nearby_ability",
  "ability": "memosprite_skill",
  "slot": "skill_2",
  "who": "my_memosprites",
  "user_action": { "type": "apoli:heal", "amount": 4 }
}
```

### `fulkor_lib:send_event` (action) + `fulkor_lib:action_on_event` (power type)
Your own named events, for anything `action_on_ability` doesn't cover ("my plunge landed", "a teammate pinged me").
```json
{ "type": "fulkor_lib:send_event", "event": "my_pack:plunge_hit" }
```

| Field | Type | Default | Description |
|---|---|---|---|
| `event` | id, required | | The event's name (any id you make up) |
| `on` | `target` / `actor` | `target` | Bi-entity only: who receives it. As an entity action it goes to that entity itself |

Send it to others with `apoli:area_of_effect` (bi-entity: actor = you, target = each one around you).

```json
{
  "type": "fulkor_lib:action_on_event",
  "event": "my_pack:plunge_hit",
  "entity_action": { "type": "apoli:heal", "amount": 2 }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `event` | id or list, required | | Which event(s) |
| `entity_action` | entity action | none | Runs on the holder (whoever received it) |
| `sender_action` | entity action | none | Runs on whoever sent it |
| `bientity_action` | bi-entity action | none | actor = the sender, target = the holder |
| `cooldown` | ticks | `0` | Can't run again for this long |

Events that trigger more events stop after 4 levels (no endless loops).

**Example: a weapon, "after using your burst, +20% Energy Recharge for 10 s".** Give the weapon this power (e.g. an
`apoli:multiple` power gated by an equipped-item condition); nothing in the character's burst needs to change:
```json
{
  "type": "fulkor_lib:action_on_ability",
  "ability": "burst",
  "condition": { "type": "apoli:equipped_item", "equipment_slot": "mainhand",
                 "item_condition": { "type": "apoli:ingredient", "ingredient": { "item": "my_pack:engulfing_lightning" } } },
  "entity_action": { "type": "fulkor_lib:modify_attribute", "attribute": "energy_recharge", "amount": 0.2, "duration": 200,
                     "id": "my_pack:weapon_er" }
}
```
**Example: a buff from a teammate.** The teammate's ability grants this power to you with `apoli:grant_power`; from
then on, your own burst triggers it.

---
