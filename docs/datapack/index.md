# Fulkor Lib: datapack reference

Everything Apoli related.

| Kind | Id | Description |
|---|---|---|
| Power type | `fulkor_lib:genshin_info` | What the origin is: character, element, weapon, etc |
| Entity condition | `fulkor_lib:genshin_info` | Checks an entity's genshin_info |
| Entity + Bi-entity action | `fulkor_lib:genshin_damage` | A Genshin hit on the entity or from Actor to Target |
| Extra field on any power | `"genshin_hud"` | allows the power to display on the HUD, Ability circles, energy etc. |
| Extra field on any power | `"field"` | Teams: If the ability works on-field, off-field or both. |
| Extra field on any power | `"show_off_field"` | Teams: Show the power's Apoli bar under its off-field character's name |
| Entity + Bi-entity action | `fulkor_lib:genshin_shield` | Shield on the entity or from Actor to Target |
| Entity + Bi-entity action | `fulkor_lib:genshin_heal` | Heal on the entity or from Actor to Target |
| Entity + Bi-entity action | `fulkor_lib:set_health` | Health set to an exact value |
| Entity action | `fulkor_lib:modify_attribute` | Attribute Buff |
| Entity action | `fulkor_lib:apply_power` | Power Buff |
| Entity action | `fulkor_lib:lock_team_swap` | Teams: no swapping for a duration |
| Energy | action `fulkor_lib:modify_energy`, condition `fulkor_lib:energy`, expression values `genshin_energy` / `genshin_energy_max` | Give / read anyone's burst energy |
| Expressions | values `genshin_energy`, `genshin_energy_max` (+ `actor_` / `target_`), stats via `attribute[fulkor_lib:...]` | Every fulkor_lib value and expression field |
| Entity + bi-entity condition | `fulkor_lib:affected_aura` | Checks if entity has an Aura |
| Items | `fulkor_lib:primogem`, `wish` | Items and Currency inside wallet. |
| Entity actions + condition | `fulkor_lib:unlock_character`, `lock_character`, `has_character` | Check, grant and remove ownership of 4 / 5 Star characters |
| Entity condition + entity action | `fulkor_lib:currency`, `fulkor_lib:modify_currency` | Read / change a currency in a player's wallet |
| Entity + bi-entity actions | `fulkor_lib:projectile_rain` | Summon projctiles as a Rain |
| Fields | actions `fulkor_lib:cast_field`, `remove_field`, conditions `in_field`, `field_owner`, command `/fulkor_lib field list` | Areas that act on whoever is inside, on entering and leaving |
| Questlines | power `fulkor_lib:questline`, actions `quest_progress`, `reset_questline`, condition `quest_progress` | A personal quest line in one power, saved progress |
| Parties | power `fulkor_lib:party_info`, action `action_on_party`, conditions `in_party`, `same_party`, `party_size`, `/fulkor_lib party` | Party system, allying with others |
| Domains | actions `fulkor_lib:enter_domain`, `leave_domain`, condition `in_domain`, command `/fulkor_lib domain` | Domains |
| Power + Action | `action_on_event`, action `send_event` | Custom event system |
| Entity + Bi-entity actions | `fulkor_lib:camera_shake`, `play_camera`, `stop_camera`, `play_pose`, `stop_pose` | Camera moves and body poses |
| Power types | `fulkor_lib:screen_color`, `fulkor_lib:sound_filter` | Selective color screen and changing how Sound is heard. |
| Entity + Bi-entity actions | `fulkor_lib:play_effect`, `stop_effect`, `trigger_effect`, `set_effect_params` | Effekseer effects via AAA Particles|
| Power types | `fulkor_lib:action_on_ability`, `action_on_nearby_ability`,`fulkor_lib:action_when_healed`, `action_on_healing`, `action_when_shielded`, `action_on_shielding`, `action_when_reacted`, `action_on_reaction`, `action_when_damaged` | Listeners for things happening|
| Artifacts | condition `artifact_set`, command `/fulkor_lib artifact` | Check what artifact set you have on + the command |
| Attributes | Way too many to list here, check [Attributes](stats-artifacts.md#12-stats) | Genshin Stats |
| Memosprites | actions `summon_memosprite`, `dismiss_memosprite`, `target_memosprite`, `cast_memosprite_skill`, `at_memosprite_target`, conditions `has_memosprite`, `is_memosprite`, `ally_memosprite`, `has_memosprite_target`, `memosprite_target`, power `action_on_memosprite`; riding: `ride` block, action `ride_memosprite`, condition `rider_input` | Summon memosprites (pets). |

## Data files

Data and Asset files that the mod reads. `<ns>` = your
namespace (your pack's folder name under `data/` or `assets/`); the file name becomes the id (`<ns>:<name>`).

**Data**

| File | Description | Examples |
|---|---|---|
| `data/<ns>/fulkor_lib/domain/<name>.json` | Domains | [Domains: the fields](domains.md#top-level-fields) · step by step: [DOMAINS_AND_ARTIFACTS_GUIDE.md A4](../guide/domain.md#a4-write-the-domain-file) |
| `data/<ns>/structure/<name>.nbt` | Room that can be used in domains (structure block) | [Domains: rooms](domains.md#rooms) · step by step: [DOMAINS_AND_ARTIFACTS_GUIDE.md A1-A3](../guide/domain.md#a2-save-each-room-with-a-structure-block) |
| `data/<ns>/fulkor_lib/artifact_set/<name>.json` |Artifact set, pieces names, effects | [An artifact set](stats-artifacts.md#an-artifact-set) · step by step: [DOMAINS_AND_ARTIFACTS_GUIDE.md B1](../guide/artifact-set.md#b1-write-the-set-file) |
| `data/<ns>/fulkor_lib/party_type/<name>.json` | Custom party types, sizes, domain entry | [Your own party types](parties-quests.md#your-own-party-types) · step by step: [DOMAINS_AND_ARTIFACTS_GUIDE.md C3](../guide/parties.md#c3-make-your-own-party-type) |
| `data/<ns>/fulkor_lib/weapon/<name>.json` | Custom weapons | [Weapons](items-sounds.md#weapons) |
| `data/fulkor_lib/tags/item/weapon/<type>.json` | Make Vanilla/Modded items count as Genshin weapon types | [Weapon types](items-sounds.md#weapon-types) |
| `data/<ns>/fulkor_lib/memosprite/<name>.json` | Custom memosprites | [Memosprites](hunts-memosprites.md#25-memosprites) |
| `data/<ns>/fulkor_lib/banner/<name>.json` | Wish banners | [Wish banners](teams.md#wish-banners) |

**Assets**

| File | Description | Examples |
|---|---|---|
| `assets/<ns>/models/item/weapon/<name>.json` (bows also `<name>_pulling_0/1/2.json`) | A weapon's model | [Weapons](items-sounds.md#weapons) ("Looks" at the end) |
| `assets/<ns>/models/item/artifact/<set>/<piece>.json` | An artifact set's look per piece | [Artifact looks](stats-artifacts.md#looks-textures) · step by step: [DOMAINS_AND_ARTIFACTS_GUIDE.md B4](../guide/artifact-set.md#b4-looks-art) |
| `assets/<ns>/textures/gui/genshin/<character>/skill.png`, `burst.png` | A character's HUD ability icons | [Character icons](hud.md#6-character-icons) |
| `assets/<ns>/textures/gui/genshin/<character>/portrait.png` | A character's portrait in all team screens | [Portraits](hud.md#portraits) |
| `assets/fulkor_lib/sounds.json` + `assets/<ns>/sounds/<file>.ogg` | Reaction and domain sounds (Ogg Vorbis, mono) | [Sounds](items-sounds.md#sounds) |
| `assets/<ns>/geo/memosprite/<name>.geo.json`, `animations/memosprite/<name>.animation.json`, `textures/memosprite/<name>.png` | A memosprite's model, animations and texture (GeckoLib) | [Memosprites](hunts-memosprites.md#25-memosprites) ("Looks") |

**Built into the mod** (A datapack file at the same path replaces the built-in one)

| File | What it is | Explanation |
|---|---|---|
| `data/fulkor_lib/enchantment/*.json` | The artifact substats | [Substats](stats-artifacts.md#substats) |
| `data/fulkor_lib/party_type/genshin.json`, `basic.json` | The built-in party types | [Your own party types](parties-quests.md#your-own-party-types) |
| `data/fulkor_lib/damage_type/`, `tags/damage_type/` | The Genshin damage types (death messages are in the lang file) | [Items and sounds](items-sounds.md#23-items-and-sounds) ("Death messages") |
| `data/fulkor_lib/dimension/domain.json`, `dimension_type/domain.json` | The domains void dimension | [Domains](domains.md#20-domains) |
| `data/fulkor_lib/fulkor_lib/banner/character.json`, `weapon.json`, `constellation.json` | The default wish banners | [Wish banners](teams.md#wish-banners) |

Contents:

0. [Data Files](#data-files)
1. [Requirements](core.md#1-requirements)
2. [Power: genshin_info](core.md#2-power-fulkor_libgenshin_info)
3. [Condition: genshin_info](core.md#3-condition-fulkor_libgenshin_info)
4. [Action: genshin_damage](core.md#4-action-fulkor_libgenshin_damage)
5. [Field: genshin_hud](hud.md#5-field-genshin_hud)
6. [Character icons](hud.md#6-character-icons)
7. [Elements, gauge and reactions](elements.md#7-elements-gauge-and-reactions)
8. [Full example: a Genshin origin](elements.md#8-full-example-a-genshin-origin)
9. [Commands](commands.md#9-commands)
10. [Player options](commands.md#10-player-options)
11. [Troubleshooting](commands.md#11-troubleshooting)
12. [Stats](stats-artifacts.md#12-stats)
13. [Artifacts](stats-artifacts.md#13-artifacts)
14. [Condition: affected_aura](conditions-events.md#14-condition-fulkor_libaffected_aura)
15. [Event powers](conditions-events.md#15-event-powers-action_when_-and-action_on_)
16. [Apoli's modify_damage and Genshin damage](conditions-events.md#16-apolis-modify_damage-and-genshin-damage)
17. [Effects](effects-camera.md#17-effects-effekseer-through-aaa-particles)
18. [Camera and poses](effects-camera.md#18-camera-and-poses) (+ screen_color, sound_filter)
19. [Listening: ability use and your own events](effects-camera.md#19-listening-ability-use-and-your-own-events)
20. [Domains](domains.md#20-domains)
21. [Parties](parties-quests.md#21-parties)
22. [Questlines](parties-quests.md#22-questlines)
23. [Items and sounds](items-sounds.md#23-items-and-sounds) (Primogem, Wish, wallet, weapons, weapon types, matching_weapon, refinements, weapon_refinement, elemental_infusion, element_immunity, disable_attack, replace_held, projectile_rain, sounds, death messages)
24. [Hunts and lifesteal](hunts-memosprites.md#24-hunts-and-lifesteal)
25. [Memosprites](hunts-memosprites.md#25-memosprites)
26. [Teams](teams.md#26-teams-experimental) (the picker, field, swapping, scope, gear in a team, energy, bench stats, party buffs, Elemental Resonance, owning characters, wish banners, tutorial)
27. [Fields](fields.md#27-fields) (cast_field, remove_field, in_field, field_owner: areas that act on whoever is inside)

---

> All commands start with `/fulkor_lib` (e.g. `/fulkor_lib party invite`). Everything is op only except the party
> commands, and `domain start` / `accept` /
> `decline` / `leave` for yourself (domain start needs a party type with domains).