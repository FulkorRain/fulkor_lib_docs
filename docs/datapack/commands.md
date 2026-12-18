# Commands, options and troubleshooting

## 9. Commands

Every command starts with `/fulkor_lib`. Op = needs op (permission level 2); anyone = every player.

| Command | Who | What it does |
|---|---|---|
| `/fulkor_lib domain start <domain>` | anyone* | Starts a domain for you: alone, or (party leader) for the whole party once everyone accepts (section 20) |
| `/fulkor_lib domain start <domain> <player>` | op | Sends that player in alone, right away |
| `/fulkor_lib domain accept` / `decline` | anyone | Answers your party leader's domain start |
| `/fulkor_lib domain leave` | anyone | Gives up the domain (the party leader leaving takes everyone out) |
| `/fulkor_lib domain leave <player>` | op | Takes that player out |
| `/fulkor_lib domain list` | op | Every domain file (with its error, if any) and the running domains |
| `/fulkor_lib artifact give <players> <set> [piece\|random]` | op | A new artifact with 4 random level 1 substats |
| `/fulkor_lib artifact give <players> <set> <piece> <s1> <s2> <s3> <s4>` | op | An artifact with exactly these substats (level 1) |
| `/fulkor_lib artifact sets` | op | Every loaded artifact set |
| `/fulkor_lib artifact open [player]` | op | Opens the artifact menu (players use their key) |
| `/fulkor_lib weapon give <players> <weapon> [refinement]` | op | A weapon from `fulkor_lib/weapon/` (section 23), at a refinement rank 1-5 (default 1) |
| `/fulkor_lib weapon list` | op | Every loaded weapon |
| `/fulkor_lib constellation get <target>` | op | The target's current character and its constellation |
| `/fulkor_lib wallet get <player>` / `set` / `add <player> <primogem\|wish> <amount>` | A player's wallet (op) |
| `/fulkor_lib constellation set <targets> <0-6>` | op | Sets the current character's constellation |
| `/fulkor_lib constellation give <players> <character> [negative] [count]` | op | Stella Fortunas for that character (`negative` true = negative ones) |
| `/fulkor_lib memosprite summon <memosprite> [memomaster]` | op | Summons a memosprite for you (or that entity) 2 blocks ahead (section 25) |
| `/fulkor_lib memosprite dismiss <memomaster> [<memosprite>\|all]` | op | Dismisses that one, all, or (none) the oldest |
| `/fulkor_lib memosprite list` | op | Every memosprite that is out, by memomaster, with what its AI is doing |
| `/fulkor_lib field list` | op | Every live field: owner, id, categories, shape, centre, time, who is inside (section 27) |
| `/fulkor_lib party create` | anyone | A party of your `party_info` type and size; you lead it |
| `/fulkor_lib party invite <player>` | anyone (leader) | Invites someone with the same party type |
| `/fulkor_lib party accept` | anyone | Joins the party of your latest invite |
| `/fulkor_lib party leave` | anyone | Leaves (the leader leaving disbands the party) |
| `/fulkor_lib party kick <name>` | anyone (leader) | Removes a member (offline too) |
| `/fulkor_lib party list` | anyone | Members, leader, origins |
| `/fulkor_lib party edit ally_pvp <true\|false>` | anyone (leader) | Whether members can hurt each other (default false) |
| `/fulkor_lib party force_leave <player>` | op | Takes a player out of their party |
| `/fulkor_lib team set\|clear\|swap\|info ...` | op | Teams (experimental, section 26) |
| `/fulkor_lib banner list\|choices\|focus\|pull\|pity\|history\|reset ...` | op | Wish banners (section 26) |
| `/attribute <target> fulkor_lib:<stat> ...` | op | Vanilla's attribute command works on every stat (base set, modifier add/remove) |

\* `domain start` for non-ops needs a `party_info` whose party type can do domains (like `genshin`).

Questlines have no commands
(by design: drive them with actions).

---

## 10. Player options

Each player's own HUD, reaction text and damage number settings. Change them in game: Mods → Fulkor Lib → Config (NeoForge's mods list, or Mod
Menu on Fabric). Every change shows right away. They are saved in `config/fulkor_lib-client.json` (created on first
launch), which can also be edited by hand. Both HUDs always hide while a menu is open (not chat): menus blur and darken
everything behind them. Reset to Defaults (bottom of the settings screen) puts every option back; the one on the
**Team HUD...** page resets only that page. Both ask once more ("Click again to reset") before resetting.

**Skill / Burst HUD**

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | `false` hides the skill and burst circles. |
| `scale` | `1.0` | Size (0.5 to 4). At 1.0 the burst circle is 34 GUI pixels wide, the skill circle 26. |
| `marginRight` | `20` | Distance from the right edge of the screen, in GUI pixels. |
| `marginBottom` | `20` | Distance from the bottom edge. |
| `decimalsUnderTen` | `true` | Show tenths of a second (4.3) once under 10 s. |

**Memosprite HUD** (see [Memosprites: the HUD](hunts-memosprites.md#its-hud-circle-hud))

| Option | Default | Description |
|---|---|---|
| `memospriteHud` | `top` | Where the circles go: `top` (above the hearts and hunger), `left` or `right` (beside the hotbar), or `off`. |
| `memospriteScale` | `1.0` | Size (0.5 to 4). At 1.0 a circle is 22 GUI pixels wide. |
| `memospriteOffsetX` | `0` | Moves the circles right (negative = left), in GUI pixels. |
| `memospriteOffsetY` | `0` | Moves the circles up (negative = down). |

**Team HUD** (see [The team HUD](teams.md#the-team-hud); settings screen: Team HUD...)

| Option | Default | Description |
|---|---|---|
| `teamHud` | `true` | `false` hides the team list. |
| `teamHudScale` | `1.0` | Size (0.5 to 4). At 1.0 a portrait is 22 GUI pixels wide. |
| `teamHudOffsetX` | `0` | Moves the list right (negative = left), in GUI pixels. |
| `teamHudOffsetY` | `0` | Moves the list up (negative = down). |
| `teamHudStyle` | `genshin` | `genshin` (clean portraits, names, a badge when the Burst is ready) or `classic` (portraits with energy rings). |
| `teamHudSmallOffField` | `true` | Genshin look: off-field portraits a bit smaller than the on-field one. `false` = all the same size. |
| `teamHudSwapText` | `true` | `false` hides the "Swap: 1-4" text and its bar while the swap window is open (the gold slot numbers still show). |
| `teamHudLockText` | `true` | `false` hides the "Swap locked" text above the list (its bar stays). |
| `teamPickerCountdownText` | `both` | The team picker countdown's texts: `both`, `hud` (only the action-bar text over the hotbar), `team` (only the line above the team list) or `none`. The "cancelled" message always shows. |
| `teamHudNameWidth` | `1.0` | How much room names get (0.5 to 3; 1.0 = 64 GUI pixels at size 1.0). |
| `teamHudNameShrink` | `true` | A name too long for its room gets smaller to fit (down to 70%), before anything else. |
| `teamHudNameTwoLines` | `false` | A name still too long goes on a second line (else it ends in ".."). |
| `artifactStatsOnHover` | `true` | Hovering a character's icon in the artifact menu also lists every stat its artifact row gives (substats + set bonuses). `false` = only the name and "On field". Settings screen: Team HUD... > *Artifact Stats on Hover*. |

**Reaction text** (see [Elements, gauge and reactions](elements.md#7-elements-gauge-and-reactions))

| Option | Default | Description |
|---|---|---|
| `reactionText` | `all` | Which reaction names float up: `all`, `mine` (reactions you or your memosprites caused), or `off`. |
| `reactionTextScale` | `1.0` | Size (0.5 to 3) of the reaction text and the damage numbers. |

**Damage numbers** (see [Elements, gauge and reactions](elements.md#7-elements-gauge-and-reactions))

| Option | Default | Description |
|---|---|---|
| `damageNumbers` | `all` | Which damage and heal numbers show: `all`, `mine` (hits / heals by you or your memosprites), or `off`. |
| `damageNumbersOn` | `all` | Over which entities: `all`, `mobs` or `players`. |

---

## 11. Troubleshooting

| Problem | Cause / fix |
|---|---|
| Pressing the ability key does nothing | Apoli's Primary Active / Secondary Active keys start unbound. Bind them in Options > Controls. (Origins has its own similarly named keys; the powers above use Apoli's.) |
| The burst never activates | Its `condition` (full energy) isn't met: check the energy fills up (skill, hits). |
| No circles at all | The power has no `"genshin_hud"`, the player doesn't have the power, or `enabled` is `false` in the player's options. |
| Circles without icons | genshin_info has no `character`, or the files aren't at `textures/gui/genshin/<character>/skill.png` / `burst.png`. |
| Team screens show the blocky item icon, not the portrait | The file isn't where the mod looks (see [Portraits](hud.md#portraits)): check the namespace, the `character` (or `portrait`) value and the `.png` name; the resource pack is off; or the player doesn't have the server's resource pack. |
| A HUD icon or portrait looks jagged | The picture's own edges are hard (only fully solid or fully empty pixels) or it is very small. Redraw it with anti-aliased edges at 128x128 or more (see [Clean edges on HUD pictures](hud.md#clean-edges-on-hud-pictures)). |
| Burst circle is white | genshin_info has no `element` (or an unknown one). |
| Damage action does nothing | Check the log for `fulkor_lib:genshin_damage`: no element anywhere, or a misspelled element. |
| A power failed to load | Apoli logs the file and the field. A wrong `genshin_hud` value is logged by Fulkor Lib as a warning and ignored. |
| Changed the datapack but nothing changed | Run `/reload`, or copy the new version into the world's `datapacks` folder (adding a pack copies it). |

---
