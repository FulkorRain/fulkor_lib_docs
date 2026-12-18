# Aura condition, event powers, damage modifiers

## 14. Condition: `fulkor_lib:affected_aura`

Is the entity under an aura? As an entity condition it checks the entity itself; as a bi-entity condition it
checks the target (use it in `bientity_condition` fields, or wrap the entity version in `apoli:target_condition` /
`apoli:actor_condition`).

```json
{ "type": "fulkor_lib:affected_aura", "element": ["electro", "quicken"], "comparison": ">=", "compare_to": 1 }
```

| Field | Required | Default | Description |
|---|---|---|---|
| `element` | no | any aura | One name or a list: `pyro`, `hydro`, `electro`, `cryo`, `dendro`, or `quicken` (the Dendro + Electro aura Aggravate / Spread use) |
| `comparison` | no | `>=` | `<`, `<=`, `>`, `>=`, `==`, `!=` |
| `compare_to` | no | | The aura's gauge must compare true. Number or Apoli expression (evaluated for the entity; bi-entity: the actor) |
| `frozen` | no | | `true` = must be Frozen, `false` = must not be. Given alone, only Frozen is checked |

`{ "type": "fulkor_lib:affected_aura" }` = "has any aura". Invert it with `"inverted": true` for "has no aura".
Geo and Anemo never stay as an aura. Works on the client too (from the aura data the server sends).

---

## 15. Event powers (`action_when_*` and `action_on_*`)

Power types that run actions when something Genshin happens. They all share the same fields; each lists which ones
mean something for it. Only Fulkor Lib's own healing, shields, reactions and Genshin hits trigger them.

| Power type | Triggers when | The other side is |
|---|---|---|
| `fulkor_lib:action_when_healed` | `genshin_heal` heals the holder | the healer |
| `fulkor_lib:action_on_healing` | the holder heals someone with `genshin_heal` (themselves too) | the one healed |
| `fulkor_lib:action_when_shielded` | the holder gets a shield from `genshin_shield` or a Crystallize crystal | the giver |
| `fulkor_lib:action_on_shielding` | the holder gives a shield (themselves too; picking up a crystal = shielding yourself) | the one shielded |
| `fulkor_lib:action_when_reacted` | a reaction happens on the holder | whoever caused it |
| `fulkor_lib:action_on_reaction` | the holder causes a reaction on something | the one it happened on |
| `fulkor_lib:action_when_damaged` | the holder takes a Genshin hit (elemental, physical or reaction damage) | the attacker |

Example: Raiden gets 2 energy when she causes Aggravate, at most once a second:
```json
{
  "type": "fulkor_lib:action_on_reaction",
  "reaction": "aggravate",
  "entity_action": { "type": "apoli:change_resource", "resource": "my_pack:raiden/energy", "change": 2 },
  "cooldown": 20
}
```

### Actions

| Field | Description |
|---|---|
| `entity_action` | On the holder |
| `source_action` | `when_healed` / `when_shielded`: on the healer / shield giver |
| `attacker_action` | `when_reacted` / `when_damaged`: on whoever caused it |
| `target_action` | `on_*`: on the one the holder healed / shielded / reacted on |
| `bientity_action` | `when_*`: actor = the other side, target = the holder. `on_*`: actor = the holder, target = the other side. Use `apoli:actor_action` / `apoli:target_action` / `apoli:and` to pick either or both |

The other side's actions don't run when there is no other side (e.g. a hit with no attacker).

### Filters (all optional)

| Field | Used by | Description |
|---|---|---|
| `comparison` + `compare_to` | all | The amount: health healed (after Healing Bonus), shield HP (after shield strength), reaction damage (below), hit damage. `compare_to` is a number or an Apoli expression (for the holder); `comparison` defaults to `>=` |
| `gauge_comparison` + `gauge_compare_to` | reactions, `when_damaged` | Reactions: how much gauge the reaction took off the aura. `when_damaged`: the gauge the hit applied (0 if it applied none) |
| `element` | shields, reactions, `when_damaged` | One or a list. Shields: the shield's element or `none`. Reactions: the element that triggered it (`physical` for an axe / mace Shatter). `when_damaged`: the hit's element (or `physical`) |
| `aura_element` | reactions | The aura it reacted with: `pyro`, `hydro`, `electro`, `cryo`, `dendro`, `quicken` (Aggravate / Spread). Shatter = `cryo`, Hyperbloom / Burgeon = `dendro` |
| `reaction` | reactions, `when_damaged` | One or a list: `melt`, `vaporize`, `overloaded`, `electro_charged`, `superconduct`, `frozen`, `swirl`, `crystallize`, `shatter`, `burning`, `bloom`, `quicken`, `aggravate`, `spread`, `hyperbloom`, `burgeon`. `when_damaged`: only reaction damage of those reactions |
| `id` | shields | The shield's id (`genshin_shield`'s `id`; Crystallize shields are `fulkor_lib:crystallize`) |
| `reaction_damage` | `when_damaged` | `true` = only reaction damage (Overloaded, Swirl, Bloom...), `false` = only normal Genshin hits |
| `category` | `when_damaged` | `normal_attack`, `charged_attack`, `plunging_attack`, `skill`, `burst` or `none` |
| `cooldown` | all | Ticks before this power can trigger again (default 0) |

### What "amount" and "gauge" are for reactions

| Reaction | Amount (damage) | Gauge taken off the aura |
|---|---|---|
| Vaporize, Melt, Shatter (geo) | the whole triggering hit | the gauge used up (Shatter: 0) |
| Aggravate, Spread | the whole triggering hit (with its +flat) | the Quicken gauge it took (1, 2, 3...) |
| Electro-Charged | the first hit only | the gauge used up |
| Overloaded, Swirl | its damage to this target (Overloaded: 0 if the 5 s limit skipped it) | used up / the whole swirled aura |
| Hyperbloom, Burgeon | the core's hit on this target (one trigger per target hit) | 0 |
| Shatter (axe / mace) | the melee hit | 0 |
| Bloom, Burning, Frozen, Quicken, Superconduct, Crystallize | 0 (Bloom's cores explode later; their hits are `when_damaged` with `reaction: bloom`) | used up (Crystallize: the whole aura; Burning on a pyro aura: 0) |

Reactions caused by other reactions (Swirl spreading onto a hydro target, Superconduct spreading cryo) trigger too,
credited to the same attacker. An action that triggers the same power again (say `when_damaged` dealing damage to
the holder) stops after a few levels, so it can't loop forever; still, give such powers a `cooldown`.

---

## 16. Apoli's `modify_damage` and Genshin damage

**Yes, `apoli:modify_damage_taken` / `modify_damage_dealt` change Genshin damage**, the same way as any other hit.
Fulkor Lib works out the Genshin damage first (stats, reactions, RES...) and then calls the normal hurt, and Apoli
changes the amount at the very start of hurt. So the modifiers apply on top of the final Genshin number, then
shields soak what is left (in raw HP), then armor / enchantments reduce whatever passes a shield.

To pick Genshin damage, use a `damage_condition`:

| You want | `damage_condition` |
|---|---|
| any Genshin elemental hit (not reactions, not physical) | `{ "type": "apoli:in_tag", "tag": "fulkor_lib:genshin" }` |
| any Genshin reaction damage | `{ "type": "apoli:in_tag", "tag": "fulkor_lib:genshin_reaction" }` |
| one element's hits | `{ "type": "apoli:type", "damage_type": "fulkor_lib:genshin/electro" }` |
| one element's reaction damage | `{ "type": "apoli:type", "damage_type": "fulkor_lib:genshin_reaction/pyro" }` (also `genshin_reaction/shatter`, `genshin_reaction/superconduct`) |
| `genshin_damage` with `"element": "physical"` | `{ "type": "apoli:type", "damage_type": "fulkor_lib:physical" }` |

Example: take 30% less electro damage.
```json
{
  "type": "apoli:modify_damage_taken",
  "damage_condition": { "type": "apoli:type", "damage_type": "fulkor_lib:genshin/electro" },
  "modifier": { "operation": "multiply_total", "amount": -0.3 }
}
```
Notes: the amount `fulkor_lib:action_when_damaged` sees is the Genshin number before Apoli's modifiers. For
Genshin-style damage changes prefer the stats (DMG bonus, RES): they are part of the Genshin formula.

---
