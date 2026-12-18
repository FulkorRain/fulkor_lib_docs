# Part B: an artifact set

An artifact set = a set file (names + bonuses), optionally bonus powers, and optionally looks. The 5
artifact items already exist; a set just gives them a name, a bonus and art.

## B1. Write the set file
`data/my_pack/fulkor_lib/artifact_set/my_set.json` (id `my_pack:my_set`):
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

- `description` is only the text in the tooltip; what really happens is `stats` and `powers`.
- `stats`: always on while the bonus is active. Stat names as in `fulkor_lib:modify_attribute`; `"operation"`: `flat`
  (default), `percent` (of the base), `multiply_total` or `base` (added to the base). % stats (`electro_damage_bonus`, `energy_recharge`...)
  use flat `0.15` = +15%.
- `powers`: any Apoli powers; the player has them while the bonus is active.

## B2. A bonus that does something special (a power)
`data/my_pack/powers/artifacts/my_set_four.json` (it doesn't need to be in any origin):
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
Ideas: `action_on_reaction` (after a reaction), `action_when_shielded`, `apoli:attribute` with an
`affected_aura` condition, `action_on_event`... anything a power can do.

## B3. Try it

1. `/reload`, `/fulkor_lib artifact sets` (your set should be listed).
2. `/fulkor_lib artifact give @s my_pack:my_set flower` (and plume, sands, goblet, circlet). Each has 4 random level 1 substats.
3. Bind Open Artifacts (Controls > Fulkor Lib), open it, put pieces in the top row (Flower, Plume, Sands, Goblet,
   Circlet). 2 pieces = `two_piece`, 4 = `four_piece` too. Hover the row's character icon to see the stats it gives (or right-click the slot in the team picker for the full stat sheet).
4. Level substats up in the menu's Enhance row: artifact + catalyst, press Enhance (gold block 1 random +1,
   diamond reset, emerald reroll, nether star reset + one to level 5; needs level 15).
5. Give them as domain rewards: `{ "type": "artifact", "sets": ["my_pack:my_set"] }` in a domain's `reward` `drops`.

## B4. Looks (art)
Without art a piece has no texture. Give each piece a texture and a model: `assets/my_pack/textures/item/artifact/my_set/flower.png` plus
`assets/my_pack/models/item/artifact/my_set/flower.json`:
```json
{ "parent": "minecraft:item/generated", "textures": { "layer0": "my_pack:item/artifact/my_set/flower" } }
```

---
