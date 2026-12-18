# Elements, reactions and a full example

## 7. Elements, gauge and reactions

**Elements**: `pyro`, `hydro`, `electro`, `cryo`, `anemo`, `geo`, `dendro`.
(`anemo` and `geo` never stay on a target as an aura; they only react.)

**Gauge** (0 to 10): how strong the applied element is. A new aura lasts `(gauge + 1) x 3` seconds. Applying the same
element again never weakens a stronger aura. A gauge of 0 can react but never creates an aura.

**Aura icons**: every entity with an aura shows its element icon above its head (facing the camera, always full
bright). Quicken shows Dendro + Electro side by side, Frozen shows Cryo + Hydro. The icon stays solid until 3 s are
left, then blinks every 0.5 s until the aura ends; reapplying the element makes it solid again, and an aura used up
by a reaction disappears at once. Nothing to set up in JSON. To change the pictures, a resource pack replaces
`assets/fulkor_lib/textures/element/<element>.png` (`pyro`, `hydro`, `electro`, `cryo`, `dendro`, `anemo`, `geo`;
64x64 with transparency works best).

**Reactions** (trigger element on a target that has an aura of another element):

| Reaction | Elements | Effect |
|---|---|---|
| Vaporize | hydro / pyro | Damage x2 (hydro on pyro) or x1.5 (pyro on hydro) |
| Melt | pyro / cryo | Damage x2 (pyro on cryo) or x1.5 (cryo on pyro); thaws a frozen target |
| Overloaded | pyro / electro | 6 pyro damage within 3 blocks; each target can take one player's Overloaded once per 5 s (like Burgeon) |
| Electro-Charged | hydro / electro | 2 damage now, 2 more after 4 s |
| Superconduct | cryo / electro | Spreads cryo within 4 blocks; 8 s debuff: +15% from normal and charged attacks (all player melee hits included), -2 armor, -10% movement and attack speed |
| Frozen | hydro / cryo | Frozen 3 s (can't move or attack), 2 gauge cryo left |
| Shatter | geo, or axe/mace hit, on a frozen target | Unfreezes, x1.25 on that hit (more with EM) |
| Swirl | anemo on pyro/hydro/electro/cryo | 3 damage within 3 blocks, spreads the element |
| Crystallize | geo on pyro/hydro/electro/cryo | Drops a crystal; pick it up for an elemental shield: 3 HP + 1 per 2 geo gauge + 1 per EM step (50, 100, 200, 400... EM), x shield strength; 10 s, 20% less damage from its element. A player can crystallize the same entity once per 10 s (others can still); only one Crystallize shield at a time |
| Burning | pyro / dendro | Sets on fire for 2 + gauge s; pyro gauge +1 (max 6) |
| Bloom | hydro / dendro | Leaves a Dendro Core (explodes after 8 s: 2 dendro damage within 3 blocks, the causer too at 50%) |
| Quicken | dendro / electro | Quicken aura for 8 s |
| Aggravate | electro on Quicken | +2 damage on that hit |
| Spread | dendro on Quicken | +2 damage on that hit |
| Hyperbloom | electro on a Dendro Core | The core flies to a target: 3 dendro damage |
| Burgeon | pyro on a Dendro Core | The core explodes: 3 dendro damage within 3 blocks, the one who triggered it too at 50% |

**How Frozen looks.** A Frozen entity turns an icy blue (its model, armor and held items; fading in and out), snowflakes
drift off it, and it breaks into ice shards when the freeze ends (thaw, Shatter or death). A Frozen player also sees
frost around the edges of their own screen (the powder snow look, without its freeze damage). This works on every
entity, modded ones included.

**Reaction text.** Every reaction shows its name in its own color over the entity that reacted ("Vaporize",
"Overloaded"...): it pops in, rises a little and fades out after about a second. It stays where it started, a little in
front of the entity, and several reactions on one entity stack upward. Bloom, Hyperbloom and Burgeon show it on the
entity that reacted, like their events. Everyone near the entity sees it; each player can show all of them, only their
own (reactions they or their memosprites caused, their arrows included), or none, and change the size (see
[Player options](commands.md#10-player-options)). A resource pack can rename a reaction with the lang key
`fulkor_lib.reaction.<reaction>` (same names as the sounds below).

**Damage numbers.** Genshin damage shows how much it did as a number over the entity that was hit, drawn like the
reaction text: one decimal, in the hit's element color (physical in white), a little to the side so quick hits don't
cover each other. Vaporize and Melt hits are drawn bigger. The number is the damage really taken after armor and
protection enchantments (a killing blow shows the whole hit). Which hits show one:

- every Genshin hit: `fulkor_lib:genshin_damage`, Genshin weapons (catalysts, bows), reaction damage, Dendro Cores and
  everything else dealt as Genshin damage;
- plain melee hits (sword, claymore, polearm, fist) by an entity with `fulkor_lib:genshin_info` or by a memosprite,
  shown as physical.

Other damage (fall, fire, vanilla mobs, vanilla arrows...) shows nothing. A hit a shield soaks fully shows nothing.

**Heal numbers.** `fulkor_lib:genshin_heal` shows a green `+amount` over whoever it heals, the same way (the whole
heal, even at full health). The damage number options below apply to them too (`mine` = heals by you or your
memosprites). Other healing (regeneration, food, lifesteal...) shows nothing.
Everyone near the entity sees them; each player can show all of them, only their own (hits by them or their
memosprites), or none, and pick mobs, players or both (see [Player options](commands.md#10-player-options)). They are never drawn
over yourself in first person.

**Reaction sounds.** Every reaction plays a sound where it happens: on the entity that reacted; Bloom when and where
its core explodes, Hyperbloom where the core hits, Burgeon where the core explodes. Everyone within 16 blocks hears it,
on the "Players" volume slider. Each player hears at most 2 of the same reaction sound per 0.2 s (a third Overloaded
in that time is skipped; different reactions never block each other). The sound events are `fulkor_lib:reaction.<reaction>` (`melt`, `vaporize`,
`overloaded`, `electro_charged`, `superconduct`, `frozen`, `swirl`, `crystallize`, `shatter`, `burning`, `bloom`,
`quicken`, `aggravate`, `spread`, `hyperbloom`, `burgeon`). A reaction with no sound file stays silent. A resource pack
can add or replace any of them with its own `assets/fulkor_lib/sounds.json` entry, e.g.:
```json
{ "reaction.swirl": { "replace": true, "sounds": [ { "name": "my_pack:swirl", "volume": 0.8 } ] } }
```
(the file is then `assets/my_pack/sounds/swirl.ogg`: Ogg Vorbis, mono). Entering a domain plays
`fulkor_lib:domain.enter` the same way (only to the player going in; a domain can pick another with `enter_sound`). Teams:
`fulkor_lib:team.swap` (a character swap, heard around the player) and `fulkor_lib:team.picker_open` (the team picker
opening, only that player).

Damage formula for every hit: `((amount + stat scaling) + flat bonuses) x (1 + additive bonuses) x multipliers`
(details in [section 12](stats-artifacts.md#12-stats)). Reaction damage ignores invulnerability frames.

---

## 8. Full example: a Genshin origin

The important parts of a complete origin:

**`data/my_origins/powers/raiden/info.json`**
```json
{
  "type": "fulkor_lib:genshin_info",
  "character": "raiden_shogun",
  "element": "electro",
  "weapon": "polearm"
}
```

**`data/my_origins/powers/raiden/skill.json`**: Electro damage around you, +20 energy, 10 s cooldown.
```json
{
  "type": "apoli:active_self",
  "key": "key.apoli.primary_active",
  "cooldown": 200,
  "genshin_hud": "skill",
  "entity_action": {
    "type": "apoli:and",
    "actions": [
      {
        "type": "apoli:area_of_effect",
        "radius": 6,
        "shape": "sphere",
        "bientity_action": { "type": "fulkor_lib:genshin_damage", "amount": 3, "gauge": 1 }
      },
      { "type": "apoli:change_resource", "resource": "my_origins:raiden/energy", "change": 20, "operation": "add" }
    ]
  }
}
```

**`data/my_origins/powers/raiden/energy.json`**: the burst energy.
```json
{
  "type": "apoli:resource",
  "min": 0,
  "max": 60,
  "start_value": 0,
  "genshin_hud": "burst_energy"
}
```

**`data/my_origins/powers/raiden/burst.json`**: only usable with full energy, then empties it. 15 s cooldown.
```json
{
  "type": "apoli:active_self",
  "key": "key.apoli.secondary_active",
  "cooldown": 300,
  "genshin_hud": "burst",
  "condition": {
    "type": "apoli:resource",
    "resource": "my_origins:raiden/energy",
    "comparison": ">=",
    "compare_to": 60
  },
  "entity_action": {
    "type": "apoli:and",
    "actions": [
      {
        "type": "apoli:area_of_effect",
        "radius": 8,
        "shape": "sphere",
        "bientity_action": { "type": "fulkor_lib:genshin_damage", "amount": 8, "gauge": 2 }
      },
      { "type": "apoli:change_resource", "resource": "my_origins:raiden/energy", "change": 0, "operation": "set" }
    ]
  }
}
```

Neither damage action names an element: both take Electro from `info.json`.

---
