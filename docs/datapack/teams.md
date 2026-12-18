# Teams (experimental)

## 26. Teams (experimental)

**Experimental:** this part is still being built and can change.

A player can have a team of up to 4 characters and swap between them. A character is a normal origin file
(made like any origin, usually kept out of Origins' own picker with `"unchoosable": true`). It is still one
player: one health bar, one armor, one inventory. Swapping only changes which character's powers work.

### How it works

- Each slot's character has all of its origin's powers given to the player (source `fulkor_lib:team/slot_1` to
  `slot_4`).
- Each power's `field` option decides when it works. Powers that shouldn't work right now are switched off with
  Apoli's suppression, so they keep their cooldowns and resources: a Skill used before swapping out is still on
  cooldown when you swap back, and keeps counting down on the bench.
- Only Genshin characters can be in a team: the origin needs a `fulkor_lib:genshin_info` power.
- A team can have fewer than 4 characters. A character can only be in one slot: putting one that is already in
  another slot swaps the two slots.
- If a character's origin stops existing (a pack removed or renamed it, or failed to load), players who had it in a
  team keep it saved, but it acts like an empty slot: no powers, not on the team HUD, can't be swapped to (the first
  other character takes the field). Once the origin exists again (after `/reload` or a restart), it is back in its
  slot. In the team picker it shows as an empty slot; leaving that slot empty keeps it, putting someone else there
  replaces it.
- `fulkor_lib:genshin_info` always follows the active character (element, weapon, HUD icons).
- The skill / burst HUD circles, `genshin_energy` and Skill / Burst detection (`action_on_ability`,
  `action_on_nearby_ability`) only look at the active character's powers.

### The Descender and the team picker

- **The Descender** (`fulkor_lib:the_descender`) is an origin (high impact) the mod adds to Origins' origin list. It has no powers of its own; it is the player's origin while
  their characters come from the team.
- **The team picker** opens by itself for a player who is The Descender and has no team yet (each time they join until
  they pick one), and with the Team Picker key (Controls > Fulkor Lib, unbound by default): pressing it starts a
  **3-second countdown** on the action bar, then the picker opens. Taking damage, dealing damage, using a Skill or
  Burst, or dying cancels it; pressing the key again cancels it too. The key works for The Descender or anyone who
  already has a team.
- The picker looks like Origins' own: browse the characters with the arrows (icon, name with an icon of the
  character's element after it (hover it for the element's name), impact, description and every power that isn't
  hidden), with your 4 team slots on top (a filled slot is tinted with its character's element colour; the
  on-field one has a green dot; hover a slot for the full name). Click a slot, then Put in N (or Swap to N when that character is already in another slot: the
  two slots swap). Remove empties the selected slot. Nothing changes until Done, which applies the whole team
  at once; Cancel (or Esc) throws the changes away.
- **Right-click a filled slot** to see that character's stat sheet (see [The stat sheet](#the-stat-sheet)).
- Removing the on-field character: the first character left in the team goes on field right away (no swap cooldown
  or lock, the held weapon stays in your hand). Removing everyone leaves you as just The Descender; the picker then
  opens again the next time you join, and the key still works.
- It lists every origin with a `fulkor_lib:genshin_info` power, also ones that are `"unchoosable"` in Origins (keep your
  characters unchoosable so they don't show in Origins' own picker). 4 and 5-star characters show their stars and stay
  **Locked** (greyed, can't be put in a slot) until the player owns them (below).


### The stat sheet
Right-click a filled slot in the team picker: the description area turns into that character's stats. Back (or
Esc) returns; a normal click on a slot does too.

- The on-field character shows your live stats; an Off-Field (benched) one shows its bench stats (what its off-field powers
  hit with: its own artifact row, weapon slot, buffs and powers).
- It shows the saved team: a character you only put in the draft has no stats yet ("Press Done first").
- **Main** (always): HP, ATK, DEF, Elemental Mastery, Energy Recharge, then the hearts the whole team's HP gives
  (shared by the team, see "Hearts" in [Bench stats](#bench-stats-each-characters-own-stats)). Each number has its parts in grey after it, e.g. `base 1,000 +20% +40`: base (incl.
  weapon Base ATK), percent bonuses, flat bonuses (and `x1.1` if something multiplies the total).
- Then, only the stats that aren't 0: Damage (DMG Bonus, Normal / Charged / Plunging Attack, Elemental Skill /
  Burst DMG Bonus, DEF Ignore, RES Penetration), Elemental DMG Bonus (per element + Physical; these multiply the
  whole hit), Support (Healing Bonus, Shield Strength), RES (one "All Elemental RES" line when the 7 are
  equal), Reaction DMG Bonus, and Other (stats from other mods' packs, if any). Show All lists every stat,
  zeros included.
- At the bottom: the team's active Elemental Resonances (their bonuses that only apply sometimes, like Shattering Ice
  against Cryo-affected enemies, aren't stats, so they're named here instead).

### Owning characters
A character's rarity is its `genshin_info` `rarity`: `default` (always free), `4` or `5` (stars). 4 and 5-star
characters must be owned to go in a team. Ownership is per player, saved with the world. Give it with:

**Entity actions `fulkor_lib:unlock_character` / `fulkor_lib:lock_character`** (players):
```json
{ "type": "fulkor_lib:unlock_character", "character": "my_pack:raiden" }
```
`character` = the character's origin id. `lock_character` also takes it out of that player's team. Use them for
anything: a quest reward, a domain clear, an item, a shop with the wallet (`fulkor_lib:currency` +
`modify_currency`).

**Entity condition `fulkor_lib:has_character`** (players, server side): true if the player can use that character
(a default one, or an owned 4 / 5-star one).
```json
{ "type": "fulkor_lib:has_character", "character": "my_pack:raiden" }
```

- A character already in a team stays there even if not owned (e.g. a rarity added later); only `lock_character`
  takes it out.
- Commands (op): `/fulkor_lib team unlock <player> <origin>`, `team lock <player> <origin>`, `team owned <player>`.

### Wish banners
Players spend Wishes (from the wallet) on banners. Open them with the Wishes button in the team picker (next to
the Elemental Resonance names). The screen has a tab per banner (pages with arrows when there are many), the focus,
**Wish x1** / Wish x10, the last 180 pulls (History) and the results of a pull. Chances and pity are never
shown.

Banners are data files: `data/<ns>/fulkor_lib/banner/<name>.json`, loaded on `/reload`. The mod ships three,
`fulkor_lib:character`, `fulkor_lib:weapon` and `fulkor_lib:constellation`. A datapack file at the same path
(`data/fulkor_lib/fulkor_lib/banner/<name>.json`) replaces one; `"enabled": false` turns it off. A broken file is
skipped and the log says why (file name + the problem).

A banner file comes in one of two forms:

- **A preset**: `"type": "character"`, `"weapon"` or `"constellation"`. The ready-made Genshin-style banners; you
  only change numbers (chances, pity, Primogems...). See [Presets](#presets-type).
- **Your own tiers**: `"tiers": [...]`. You decide everything: what rarities exist, their chances and pity, the
  rate-up, and what drops (characters, Stellas, weapons, any item, loot tables, commands). See
  [Custom banners](#custom-banners-tiers).

Both forms share these fields:

| Field | Default | What it does |
|---|---|---|
| `name` | "Character Banner" etc. / "Wish Banner" | Tab name and title (text or text component) |
| `enabled` | true | false = the banner is gone |
| `page` | 1 | The tab page it is on. Pages go in number order; a page with more than 4 banners splits into more pages |
| `order` | 0 | Tab order inside its page (lowest first) |
| `cost` | 1 (constellation preset 2) | Wishes per pull |
| `pity_group` | the preset's type; custom banners: their own id | Banners in one group share pity counters (see [Pity](#how-pity-works)) |
| `exclude` | [] | Ids (characters / weapons) that never come out of this banner |
| `requires` | [] | What a player needs before pulling (see [Requirements](#requirements-requires)) |

**What players get**

- Characters are origins with a `genshin_info` power. A new one is unlocked; a duplicate gives its Stella
  Fortuna (and Primogems, depending on the banner).
- Stella Fortunas are for the genshin_info `character` of an origin. A Stella for a character that reached C6 is
  replaced by Primogems.
- Weapons are weapon files (their `rarity` is the star count).
- Items go to the inventory (dropped on the ground if it is full). Primogems are items too. Only Wish items
  go straight into the wallet.

#### How pity works
A pull rolls one number for the banner's tiers. The tiers are checked from top to bottom: a tier is hit when its
**hard pity** or every count is reached, or when the roll lands in its chance. Chances stack down the list: with
a 1% top tier and a 6% second tier, the second one gets the roll's next 6%. A tier without a `chance` takes everything
that's left (put it last).

Each tier has a counter: pulls since that tier last gave something. Every pull adds 1 to each tier, the tier
that gives something goes back to 0. Soft pity, hard pity and `every` read that counter. A 5-star on the pull where
the 4-star was due pushes the 4-star one pull later (like Genshin).

Counters, focus guarantees and Path points are kept per player and per pity group. Two banners with the same
`pity_group` share them (Genshin's character banners do that), so changing the focus or switching between them keeps
pity. Counters survive restarts.

If a tier is hit but can't give anything (for example its pool is empty: no 5-star characters exist), it is skipped
and the next tiers are tried.

### Presets (`type`)
A preset banner is a ready-made set of tiers. A file only needs `type`: every number has a default.

| | Character | Weapon |
|---|---|---|
| 5-star | 1%; from pull 75 +3% per pull; certain at pull 90 | 1%; from pull 65 +3% per pull; certain at pull 80 |
| 4-star | 6%; at least one every 10 pulls | 5%; at least one every 10 pulls |
| 3-star weapon | 8% | 10% |
| Rest | 50% 1 Primogem, else nothing | same |
| 5-star focus | 50% one of the 2 picked; lost = next 5-star is a picked one | 75% one of the 3 picked; lost = next is a picked one |
| 4-star focus | 75% one of the 4 picked; lost = next 4-star is a picked one | same |

- Character banner rewards: a new 4-star also gives 2 Primogems. A duplicate gives its Stella + 50 Primogems
  (4-star: + 10); already at C6: the Stella + 100 (4-star: + 20).
- Weapon banner: Weapon Path: pick one of the 3 focused 5-star weapons. Every 5-star that isn't it is a point;
  at 2 points the next 5-star is it. Changing the Path weapon resets the points.
- Constellation banner (2 Wishes a pull): a Stella Fortuna for one of your owned 5-star characters below C6,
  or a 3-star weapon. 5% to win, +0.5% per empty pull (up to +5%), back to 5% on a win. A win is a 3-star weapon
  (90%) or a Stella (10%, +0.5% per weapon win up to +20%, back on a Stella). A Stella is 50% one of the 2 focused
  characters, else another eligible one; a lost 50/50 makes the next Stella a focused one. An empty pull gives 1
  Primogem. Needs at least 5 such characters (`min_eligible`).

```json
{
  "type": "character",
  "name": "Thunder Banner",
  "cost": 1,
  "focus_five": ["my_pack:raiden"],
  "odds": { "five_star": 1, "soft_pity_start": 75, "hard_pity": 90 },
  "rewards": { "five_duplicate": 50 }
}
```

| Preset field | Default | What it does |
|---|---|---|
| `type` | required | `character`, `weapon` or `constellation` |
| `focus_five` / `focus_four` | [] | A fixed focus (character origin ids / weapon ids). Empty = the player picks |
| `focus_five_count` | 2 (weapon 3) | How many 5-stars the player picks |
| `focus_four_count` | 4 (constellation: none) | How many 4-stars the player picks |
| `min_eligible` | 5 | Constellation: owned 5-star characters below C6 needed to pull |
| `odds` | see below | Chances in percent (1 = 1%) and counts |
| `rewards` | see below | Primogems given with character results |

`odds` for character / weapon banners: `five_star` (1), `four_star` (6 / 5), `three_star` (8 / 10),
`rest_primogem_chance` (50), `rest_primogems` (1), `soft_pity_start` (75 / 65), `soft_pity_step` (3), `hard_pity`
(90 / 80), `four_star_every` (10), `five_focus_chance` (50 / 75), `four_focus_chance` (75), `path_points` (0 / 2;
0 = no Weapon Path). For the constellation banner: `win` (5), `win_step` (0.5), `win_max_bonus` (5), `stella` (10),
`stella_step` (0.5), `stella_max_bonus` (20), `focus_chance` (50), `empty_primogems` (1).

`rewards`: `five_new` (0), `five_duplicate` (50), `five_maxed` (100), `four_new` (2), `four_duplicate` (10),
`four_maxed` (20), `stella_maxed` (100, constellation banner).

Unknown `odds` / `rewards` fields are a load error. A preset can't have `tiers`; anything a preset can't do needs a
custom banner.

### Custom banners (`tiers`)
A custom banner lists its own tiers: the possible rarities of a pull, from best to worst. Each tier says how
likely it is, how its pity works, whether it has a rate-up (focus), and what it gives (drops, or sub-tiers
that roll again).

```json
{
  "name": "Star & Steel",
  "page": 2,
  "cost": 1,
  "tiers": [
    { "id": "five", "stars": 5, "chance": 1,
      "soft_pity": { "start": 75, "step": 3 }, "hard_pity": 90,
      "focus": { "chance": 50, "count": 2, "path_points": 2, "path_name": "Star Path" },
      "drops": [
        { "type": "stella", "pool": { "rarity": 5 } },
        { "type": "weapon", "pool": { "rarity": 5 } }
      ] },
    { "id": "four", "stars": 4, "chance": 6, "every": 10,
      "drops": [
        { "type": "weapon", "pool": { "rarity": 4 }, "weight": 2 },
        { "type": "item", "item": "minecraft:diamond", "count": 3 }
      ] },
    { "id": "rest",
      "drops": [
        { "type": "item", "item": "fulkor_lib:primogem", "count": 5, "weight": 2 },
        { "type": "command", "command": "effect give @s minecraft:luck 600", "name": "Luck for 10 minutes", "icon": "minecraft:rabbit_foot" },
        { "type": "nothing" }
      ] }
  ]
}
```
One pull: the 5-star tier has 1% (rising from pull 75, certain at 90), the 4-star tier the next 6% (and at least one
every 10 pulls), everything else is "rest". At a 5-star, the focus decides first: 50% one of the player's 2 picks,
else any other 5-star Stella or weapon. In the 4-star tier, a 4-star weapon is twice as likely as the diamonds.

#### Tier fields

| Field | Default | What it does |
|---|---|---|
| `id` | required | The tier's name (unique in its list, no `/`). Pity counters are saved under it |
| `stars` | 0 | Stars shown on its results (and the gold / purple / blue colour). 0 = none |
| `chance` | none | Percent (1 = 1%). No chance = takes everything left (a "rest" tier; put it last) |
| `soft_pity` | none | `{ "start": 75, "step": 3, "max_bonus": 100 }`: from the start-th pull since this tier last gave, + step % per pull, at most + max_bonus % |
| `hard_pity` | none | This many pulls since it last gave = certain |
| `every` | none | At least one every this many pulls (like Genshin's 4-star every 10) |
| `focus` | none | A rate-up, see [Focus](#focus-and-paths) |
| `name` | "N-star focus" | The focus title on the screen |
| `drops` | | What it gives: a list of drops (see [Drops](#drops)). A tier has `drops` OR `tiers` |
| `tiers` | | Sub-tiers: when this tier is hit, its own tiers roll again with a new number |

Sub-tiers have their own counters. The constellation preset uses them: a "win" tier (5%, rising per empty pull) with
sub-tiers "stella" (10%, rising per weapon win) and "weapon" (the rest).

#### Focus and Paths

| Field | Default | What it does |
|---|---|---|
| `chance` | 50 | Percent: how often a hit of this tier is a focused one |
| `guarantee` | true | A lost focus makes the next hit of this tier focused |
| `count` | 1 | How many the player picks in the Focus view (from the tier's character / Stella / weapon pools) |
| `ids` | [] | A fixed focus (rate-up chosen by the file); players can't change it. Empty = the player picks |
| `path_points` | 0 | A Path: the player right-clicks one of their picks. Every hit of this tier that isn't it is a point; at this many points the next hit is it. 0 = no Path |
| `path_name` | "Path" (weapon preset: "Weapon Path") | What the screen calls the Path, e.g. "Character Path" |

- A lost focus picks from the tier's other drops by weight: non-focus characters / Stellas / weapons, and also its
  items, loot tables and commands.
- A Path works on any tier: on a character tier it is a "Character Path", on a Stella tier a "Constellation Path".
  Changing the Path target resets its points. One Path per banner.
- The Focus view shows the banner's first two focus tiers, and the Path can be set on the first one. More focus
  tiers still roll, but players can't pick them on the screen (use a fixed `ids` focus for those).
- Pulling is blocked until the player has picked (the screen tells them).

#### Drops
Every drop has `weight` (default 1): inside a tier, a drop with weight 2 is twice as likely as one with weight 1.
Drops that can't give anything right now (an empty pool) don't count.

| `type` | Fields | Gives |
|---|---|---|
| `character` | `pool`; `rewards` `{ "new", "duplicate", "maxed" }` (Primogems: 0 / 50 / 100) | New: the character is unlocked (+ `new` Primogems). Duplicate: its Stella Fortuna + `duplicate` Primogems (at C6: + `maxed`) |
| `stella` | `pool` (default: owned characters below C6); `rewards` `{ "maxed" }` (100) | A Stella Fortuna; Primogems instead if the character reached C6 |
| `weapon` | `pool` | The weapon item |
| `item` | `item` (an id, or `{ "id", "count", "components" }`), `count` | That item. Primogems go to the inventory; Wish items into the wallet |
| `loot_table` | `loot_table` (id), `name`, `icon` | A roll of the loot table, given to the player. `name` / `icon` = how the result looks (default: the items) |
| `command` | `command` (one or a list), `name`, `icon` | Runs the commands as and at the player (permission level 2, no chat output). `name` / `icon` = how the result looks (default "?" / paper) |
| `nothing` | | Nothing (a grey "Nothing" line) |

`icon` is an item id (or `{ "id", "components" }`). In `command`, `@s` is the player.

#### Pools
`character`, `stella` and `weapon` drops pick from a pool:

| Field | Default | What it does |
|---|---|---|
| `ids` | [] | Only these ids (origin ids / weapon ids). Empty = any |
| `rarity` | any | A number or a list: genshin_info `rarity` (4 / 5) for characters, the weapon file's `rarity` for weapons |
| `owned` | any (stella: true) | true = only characters the player owns, false = only ones they don't |
| `below_constellation` | 0 = any (stella: 6) | Only characters below this constellation |
| `exclude` | [] | Never these ids (the banner's own `exclude` also applies) |

New characters and weapons join automatic pools by themselves (no banner edits needed).

#### Requirements (`requires`)
```json
"requires": [ { "type": "stella", "pool": { "rarity": 5 }, "count": 5, "message": "Needs 5 five-star characters below C6" } ]
```
Each entry counts a pool (`type` `character`, `stella` or `weapon`, with the pool fields above) for the player; with
fewer than `count`, pulling is blocked and `message` shows (with the player's count after it). The constellation
preset uses this for `min_eligible`.

#### Tutorial: make your own banner

1. Make a datapack folder `data/my_pack/fulkor_lib/banner/` and a file `my_banner.json` in it.
2. Start with the shared fields: `"name": "My Banner"`, `"cost": 1`, and `"page"` if you want it on its own tab page.
3. Add `"tiers"`, best first. Give each an `id`, `stars` and a `chance` in percent; leave `chance` out of the last
   one so it takes the rest.
4. Add pity where you want it: `hard_pity` for a certain hit, `soft_pity` for a rising chance, `every` for "at least
   one every N pulls".
5. Fill each tier's `drops`. Use pools for characters / Stellas / weapons (`"pool": { "rarity": 5 }`), `item` for any
   item, `loot_table` for random loot, `command` for anything else. Use `weight` to make some drops more likely.
6. For a rate-up, add a `focus` to the tier: `count` for the player to pick, or `ids` for a fixed one. Add
   `path_points` (and a `path_name`) for a Path.
7. If pulling needs something, add `requires`.
8. `/reload` and open Wishes. A file with a mistake doesn't show; the log names the file and the problem.
9. Test with the commands below: `/fulkor_lib banner pull <player> <banner> 10` pulls without the screen,
   `/fulkor_lib banner pity <player> <banner>` shows every tier's counter and next chance.

Changing a banner later:

- **Rate-up rotation**: change the fixed `ids` (or let players pick) and `/reload`. Pity stays (it is per pity
  group, not per focus).
- **New characters / weapons**: nothing to do with rarity pools; with `ids` pools add them to the list.
- **Turn a banner off** without deleting it: `"enabled": false`. A mod default: put a file with `"enabled": false`
  at its path.
- **Rename a tier** only if you are fine with its pity counters starting over (they are saved by tier id).
- **Separate pity** for two banners: give them different `pity_group`s; shared pity: the same one.

#### Commands (op)

| Command | What it does |
|---|---|
| `/fulkor_lib banner list` | Every banner with its cost, pity group and focus tiers |
| `/fulkor_lib banner choices <player> <banner>` | What each focus tier can pick |
| `/fulkor_lib banner focus <player> <banner> <five\|four\|tier\|path> <ids>` | Sets a focus (five / four = the first / second focus tier) or the Path |
| `/fulkor_lib banner pull <player> <banner> <1-10>` | Pulls (pays Wishes) and prints the results |
| `/fulkor_lib banner pity <player> <banner>` | Every tier's counter, next chance and guarantee |
| `/fulkor_lib banner history <player> <banner> [lines]` | The saved pulls |
| `/fulkor_lib banner reset <player>` | Clears the player's pity, focus and history on all banners |

### The `field` option (any power file)
Add `"field"` to a power, next to its other fields (Apoli ignores it):

| Value | The power works... |
|---|---|
| `on_field` (default) | only while that character is the active one |
| `off_field` | only while that character is benched |
| `dual_field` | always, on field and benched |

```json
{ "type": "apoli:action_on_hit", "field": "dual_field", "cooldown": 40, "bientity_action": { ... } }
```

- Sub-powers of `apoli:multiple` can each have their own `field`; without one they use the multiple's.
  (Apoli logs a warning that `field` is not a field of `apoli:multiple`; it is harmless.)
- `fulkor_lib:genshin_info` is always `on_field`, whatever its file says.
- A power that is in two characters' power lists works if either of them wants it to.

### Swapping

- **Swap Character** key (Controls > Fulkor Lib, unbound by default): press it, then 1-4 within 4 seconds to
  swap to that slot. While the window is open, 1-4 don't change the hotbar; everything else (moving, jumping...)
  works as normal. Pressing the key again closes it.
- Only Genshin characters can swap (the on-field character needs a `fulkor_lib:genshin_info` power).
- If swapping isn't possible right now, the key shows why instead of opening the window.
- **Cooldown:** 1 second after a swap. It keeps counting while swapping is locked.
- **No swapping:** while dead, in a menu, riding a memosprite, plunging (and 0.2 s after a plunge ends), aiming a
  Genshin bow, and for 0.5 s after using a Skill or Burst.

### The team HUD
A list of the team at the right edge of the screen, a bit above the middle, one row per slot. It has two looks
(player option Style):

**Genshin** (default):

- the character's [portrait](hud.md#portraits) (else the origin's icon), clean at the right edge. Off-field portraits are
  a bit smaller than the on-field one (option *Smaller Off-Field*, on by default);
- the character's name left of it (long names shrink a little to fit, or can use two lines: player options); the
  on-field one has a small arrow after its name;
- when a character's Burst is ready (energy full and off cooldown), a round badge in their element's burst
  colour (a bit dimmer than the burst circle, like Genshin's team list) with their burst icon in white (`genshin/<character>/burst.png`, the same as the burst circle's) appears in a column left of the
  names. Nothing shows there otherwise.

**Classic:**

- the character's name;
- a round portrait with a burst energy ring in the character's element colour. The ring is grey while that
  character's Burst is on cooldown, and a dot shows when the Burst is ready (energy full and off cooldown).
  Characters without an energy resource have no ring;
- the on-field row stands out from the others, with a white border.

It also shows the swap state: while the 1-4 window is open (after Swap Character), each benched row shows its slot
number (the key to press) in gold, with a bar under the list; a dark wedge sweeps over the benched portraits during the 1 s swap cooldown, "Swap locked"
(with the time left and a bar) shows above the list while swapping is locked, and "Team picker in 3, 2, 1" while the
Team Picker key's countdown runs. The HUD only shows with a team, and hides in menus like the other HUD parts.
Each player can hide, resize or move it (see [Player options](commands.md#10-player-options)).

### Bars under benched characters (`show_off_field`)
An Apoli power with a `hud_render` bar (a resource, or a cooldown power such as `apoli:active_self`) can also show
that bar under its character's name in the team HUD while the character is off field. Add
`"show_off_field": true` next to its other fields (default `false`; Apoli ignores the field):

```json
{
  "type": "apoli:resource", "min": 0, "max": 10,
  "hud_render": { "should_render": true, "bar_index": 2 },
  "show_off_field": true
}
```

- Up to 2 bars per character: the first ones by `hud_render` `order` (lower first). Its other flagged bars
  are hidden while it is benched (they don't show in your own bar list either).
- Drawn in Apoli's own look (the `hud_render` texture, `bar_index` colour row and `icon_index` icon), a bit smaller,
  right under the name. Apoli itself picks the look, so `should_render`, `condition`, `max` and `inverted` work as in
  Apoli's bar list.
- A cooldown bar shows only while the power is cooling down, a resource bar always (like Apoli's).
- While a bar shows under a name, Apoli's own bar for that power is hidden, so it doesn't show twice.
- A power that the on-field character also has stays in Apoli's own bar list.
- Sub-powers of `apoli:multiple` can each have `show_off_field`; without one they use the multiple's.
- Benched characters' `on_field` powers are paused, so a resource only moves on the bench if something changes it
  there (for example a `dual_field` ticker); cooldowns keep counting down.

### Action `fulkor_lib:lock_team_swap` (entity)
Locks swapping for a while.
```json
{ "type": "fulkor_lib:lock_team_swap", "ticks": 150 }
```

| Field | Required | Description |
|---|---|---|
| `ticks` | yes | How long, in ticks (number or expression). |

Every lock (this action and the built-in ones above) can only make the lock last longer, never shorter: a
150-tick lock from a Burst stays exactly 150 ticks even though using the Burst also locks for 0.5 s.

### Personal and team buffs (`scope`)
`fulkor_lib:modify_attribute` and `fulkor_lib:apply_power` have a `scope` field:

| Value | The buff... |
|---|---|
| `personal` (default) | belongs to the character that was active when it was given. It only counts while that character is on field; on the bench its stacks and timer keep running, it just has no effect (a personal timed power is switched off). |
| `team` | counts for whoever is on field. |
| `others` | counts for every character except the one that gave it (the one active when it was given). Players without a team: nothing happens. |

- A character that leaves the team (replaced by another, or its slot cleared) loses every buff it owns and every
  buff it gave, team buffs included. Moving it to another slot keeps them.
- "Whose buff" is the character whose power gave it: from its origin, from its weapon (the one in your hand belongs
  to the on-field character, a weapon slot's to that slot's character) or from its artifact row's set powers. So a
  benched character's `off_field` power giving a `personal` buff gives it to that benched character (it counts
  once they swap in), and its `others` buff reaches everyone but itself, the on-field character included. A power
  that belongs to no team character (e.g. one given by a command) counts as the on-field character's.
- Two actions give a caster and the rest of the team different buffs, e.g. +50% ATK `personal` and +30% ATK
  `others`: on field the caster has +50%, any other character +30%.
- Players without a team: `personal` and `team` work as normal buffs; `others` does nothing.

### Artifacts and weapons in a team
The artifact menu shows one row per team slot: that character's icon (its [portrait](hud.md#portraits) if it has one; the
slot number without a team or for an empty slot), a weapon slot, then the 5 artifact pieces. Hover the icon
for the character's name with its element icon, "On field" for the on-field one, and the total stats that row's
artifacts give: every substat plus the active set bonuses, added up (the list updates as you move pieces). Players
can turn the stat list off (option `artifactStatsOnHover`). The on-field
character's row is marked. Next to the rows are 4 storage rows (artifacts only); under them, the Enhance row.

- Substats only count for their own character: the on-field row's on you, the others' on their bench stats (below).
- **Set bonuses work like weapons:** each `two_piece` / `four_piece` stat can have `"field"` (default `dual_field`;
  `base` always counts), and a set power's `field` comes from its power file (default `dual_field`). The on-field
  row gives its `on_field` / `dual_field` stats and powers; a benched character's row gives its `off_field` /
  `dual_field` powers to the player (stats only to its bench stats). So a support's 4-piece can buff the on-field
  damage dealer from the bench (`"field": "off_field"` on the power file, plus a `team` scope buff).
- Players without a team use row 1, as before. Shift-clicking an artifact puts it in the on-field row (or storage if
  that piece is taken), a weapon in the on-field weapon slot.
- A weapon slot holds that character's weapon (any Genshin weapon) while it isn't in your hand.
- **Weapon auto-swap:** if you swap while holding the old character's weapon (a Genshin weapon of their `weapon`
  type, or any Genshin weapon if they have none) and their weapon slot is empty, it goes back into their slot and the
  new character's weapon comes out of theirs into your hand (an empty hand if they have none). Holding anything else
  moves nothing.

**Weapon `field`:** each weapon stat can say when it counts (default `dual_field`); a `"base"` stat always counts.
```json
"stats": [
  { "stat": "atk", "amount": 20, "operation": "base" },
  { "stat": "energy_recharge", "amount": 0.3 },
  { "stat": "atk", "amount": 15, "field": "on_field" }
]
```

- The weapon in your hand belongs to the on-field character: its `on_field` and `dual_field` stats and powers work.
- A benched character's weapon (in its weapon slot) gives its `off_field` and `dual_field` powers to the player.
  Its stats only count for that character's bench stats.
- A weapon power's `field` comes from its power file; without one, a weapon power is `dual_field` (unlike
  character powers, which default to `on_field`). So a weapon passive meant only for its wielder on field needs
  `"field": "on_field"`.

### Energy in a team

- Each character has its own energy: its resource with `"genshin_hud": "burst_energy"`. Keep that resource
  `on_field` (the default), so the active character's energy is the one the HUD, `genshin_energy` and the
  `energy` condition see.
- `fulkor_lib:modify_energy` with `"receivers": "team"` (the default) also fills the benched characters:
  - `mode: instant`: each benched character gets the full amount;
  - `mode: particles`: each benched character gets 20% of a particle's share (its own element rule still
    applies: same element x1.2, other x0.6, white x1). The share is decided when the particle arrives: swapping
    while particles fly gives the new on-field character the full share (energy funneling).
  - `operation: set` sets every character's energy.
- `"receivers": "active"`: only the character on field.
- Each character's gain uses its own Energy Recharge (a benched character's comes from its bench stats).

### Memosprites in a team

- A memosprite belongs to the character that was active when it was summoned. It stays out after a swap, unless its
  file sets `"dismiss_on_swap": true` (then it is dismissed with reason `swapped_out` when that character leaves the
  field).
- A memosprite without its own `genshin_info` uses the element of the character that summoned it, not the active one.
- A character leaving the team dismisses every memosprite it summoned (reason `left_team`).
- Its copied stats are its summoner's: the live ones while the summoner is on field, its bench stats while benched
  (updated with the usual every-5-seconds copy).

### Bench stats (each character's own stats)
Every benched character has its own Genshin stats, worked out about once a second (and right after a swap): the
player's stats, minus what belongs to the on-field character only (its artifact row, the weapon in hand, its
personal buffs), plus that character's own: its artifact row, the weapon in its weapon slot (stats that work off
field), its personal buffs, team buffs and `others` buffs it didn't give. Everything else on the player (base values,
attribute powers working right now, `/attribute` changes) counts for every character.

They are used for:

- **Off-field hits:** `fulkor_lib:genshin_damage` gets `stats_from`:

  | Value | A hit from a benched character's power uses... |
  |---|---|
  | `owner` (default) | that character's bench stats (scaling, DMG bonuses, EM...) and, without `element`, that character's element |
  | `active` | the on-field character's stats and element (the live player) |

  A hit from the on-field character's own power always uses the live stats. Expressions that read
  `attribute[...]` directly (in `amount` or `scaling`) still read the live player.
- **Energy:** each benched character's own Energy Recharge.
- **Memosprites:** a benched summoner's stats.
- **Hearts:** max health comes from the whole team's HP: the on-field character's HP plus each benched
  character's own gained HP (artifacts, weapon, personal buffs; things every character shares, like team buffs or
  base HP, count once). So swapping doesn't change your hearts, while each character's HP stat (for scaling)
  stays its own.

### Buffing party members
There is no special party-buff action: run `fulkor_lib:modify_attribute` / `fulkor_lib:apply_power` on the other
players with one of these.

**Everyone in your party** (online, anywhere): `fulkor_lib:action_on_party` ([section 21](parties-quests.md#21-parties)).
`my_pack:bennett/burst_party`: on Burst, every party member's on-field character gets +20 ATK for 12 s:
```json
{
  "type": "fulkor_lib:action_on_party",
  "include_self": false,
  "bientity_action": { "type": "apoli:target_action", "action": {
    "type": "fulkor_lib:modify_attribute", "attribute": "atk", "amount": 20,
    "duration": 240, "id": "my_pack:bennett_burst", "scope": "team" } }
}
```
**Only party members nearby**: `apoli:area_of_effect` with `fulkor_lib:same_party`, e.g. within 10 blocks:
```json
{
  "type": "apoli:area_of_effect", "radius": 10, "shape": "sphere", "include_actor": false,
  "bientity_condition": { "type": "fulkor_lib:same_party" },
  "bientity_action": { "type": "apoli:target_action", "action": {
    "type": "fulkor_lib:modify_attribute", "attribute": "atk", "amount": 20,
    "duration": 240, "id": "my_pack:bennett_burst", "scope": "team" } }
}
```
Put either one next to the Burst's own `team` buff (an `apoli:and` entity action), so you get it too.

- `scope` is read against the receiver's team: `team` = whoever they have on field (follows their swaps; the one
  to use), `personal` = the character they have on field right now, `others` = every character of theirs but that
  one (rarely wanted).
- Players without a team get it as a normal buff.
- The same `id` from two players doesn't stack twice: like any buff with that id, it follows the `stacks` / `timer`
  rules (default: one, refreshed).
- The receiver's buff doesn't remember which of your characters gave it: if that character leaves your team, the
  buffs it gave other players stay until they run out. Keep party buffs timed.

### Elemental Resonance
A team's characters' elements (their `genshin_info` `element`) give team-wide bonuses, like in Genshin. Every element
with 2 or more characters gives its resonance, so two can be active at once; Protective Canopy needs 4
characters of 4 different elements. Each player can turn it on or off with the Resonance button in the team
picker (on by default); the picker also lists what the team would get (hover the names for what they do).

| Resonance | Needs | Effect |
|---|---|---|
| Fervent Flames | 2 Pyro | ATK +25% |
| Soothing Water | 2 Hydro | HP +25% |
| High Voltage | 2 Electro | An Electro-related reaction you cause (Overloaded, Electro-Charged, Superconduct, Quicken, Aggravate, Hyperbloom) creates 1 Electro particle worth 2 Energy (scales with Energy Recharge, shared like any particle). At most once every 6 s. |
| Shattering Ice | 2 Cryo | Cryo DMG x1.10 and Hydro DMG x1.05 against targets that are Frozen or have a Cryo aura |
| Impetuous Winds | 2 Anemo | Movement speed and attack speed +10%; Skill and Burst cooldowns -15% (cut when the cooldown starts) |
| Enduring Rock | 2 Geo | DEF +25%; while you have a shield, the on-field character's hits deal x1.10 DMG |
| Sprawling Greenery | 2 Dendro | EM +50; a Dendro-related reaction you cause (Burning, Bloom, Quicken, Aggravate, Spread, Hyperbloom, Burgeon) gives +50 EM more for 10 s (refreshed, not stacked) |
| Protective Canopy | 4 different elements | All Elemental RES and Physical RES +25% |

- The bonuses count for every character of the team, benched ones included (their bench stats too).
- Reactions count when you, your projectiles or your memosprites cause them.
- The DMG multipliers apply to normal hits and Genshin damage, not to reaction damage (Overloaded, Swirl, Bloom...).
- Skill / Burst = the powers marked `"genshin_hud": "skill"` / `"burst"`.

### Tutorial: making a team character
A team character is a normal origin. Four things make it a good one:

1. **A `genshin_info` power** (required: without it the origin is not in the team picker and can't join a team).
2. **`"unchoosable": true`** on the origin, so it only shows in the team picker, not in Origins' own (players pick
   The Descender there).
3. **Good `name` / `description` on the origin and its powers**: the team picker shows them. Mark purely technical
   powers `"hidden": true`.
4. **`field` on the powers that should work from the bench** (the default `on_field` is right for most).

`data/my_pack/origins/bennett.json`:
```json
{
  "name": "Bennett",
  "description": "A cheerful adventurer who heals and empowers the team.",
  "icon": { "item": "minecraft:blaze_powder" },
  "impact": 1,
  "order": 10,
  "unchoosable": true,
  "powers": [
    "my_pack:bennett/info",
    "my_pack:bennett/energy",
    "my_pack:bennett/burst",
    "my_pack:bennett/fired_up"
  ]
}
```
`my_pack:bennett/info` (always on field, whatever you write):
```json
{ "type": "fulkor_lib:genshin_info", "hidden": true, "character": "bennett", "element": "pyro", "weapon": "sword" }
```
`my_pack:bennett/energy` (keep the energy resource `on_field`, the default):
```json
{ "type": "apoli:resource", "genshin_hud": "burst_energy", "hidden": true, "min": 0, "max": 60, "start_value": 0 }
```
`my_pack:bennett/burst`: a Burst that buffs whoever is on field, Bennett included (`team` scope), for 12 s:
```json
{
  "type": "apoli:active_self", "genshin_hud": "burst", "name": "Fantastic Voyage",
  "description": "+20 ATK for the character on field, 12 s.",
  "key": "key.origins.quinary_active", "cooldown": 300,
  "entity_action": { "type": "fulkor_lib:modify_attribute", "attribute": "atk", "amount": 20,
    "duration": 240, "id": "my_pack:bennett_burst", "scope": "team" }
}
```
`my_pack:bennett/fired_up`: a passive that only works from the bench and helps the on-field character:
```json
{
  "type": "apoli:action_over_time", "field": "off_field", "interval": 100,
  "name": "Fired Up", "description": "While benched: the character on field gets +5% Pyro DMG.",
  "entity_action": { "type": "fulkor_lib:modify_attribute", "attribute": "pyro_damage_bonus", "amount": 0.05,
    "duration": 110, "id": "my_pack:bennett_fired_up", "scope": "others" }
}
```
`others` = every character but the giver: Bennett's own passive never buffs Bennett, and as he is benched, the one
on field gets it. A `personal` buff from the same power would go to Bennett himself (counting once he swaps in).

**Off-field hits:** a benched character's `genshin_damage` uses its own bench stats and element (`stats_from: owner`,
the default). Support artifacts / weapons: give the set or weapon power `"field": "off_field"` (or leave the default
`dual_field`) and a `team` / `others` buff, and it supports from the bench.

### Commands (op)

| Command | What it does |
|---|---|
| `/fulkor_lib team set <player> <slot 1-4> <origin>` | Puts a character in a slot (already in another slot = the two swap) |
| `/fulkor_lib team clear <player> <slot 1-4>` | Empties a slot |
| `/fulkor_lib team swap <player> <slot 1-4>` | Swaps to that slot (no cooldown or locks) |
| `/fulkor_lib team info <player>` | The team, the active slot, each character's Skill / Burst cooldown, ATK / HP / ER (bench stats for benched ones) and the HP the hearts come from, and the team's Elemental Resonances |
| `/fulkor_lib team unlock <player> <origin>` / `team lock <player> <origin>` | Owns / stops owning a 4 / 5-star character (lock also takes it out of the team) |
| `/fulkor_lib team owned <player>` | The 4 / 5-star characters they own |
| `/fulkor_lib team resonance <player> on\|off` | Turns Elemental Resonance on / off for that player (same as the picker's button) |
| `/fulkor_lib banner list` | The enabled banners |
| `/fulkor_lib banner choices <player> <banner>` | What that player can focus on it |
| `/fulkor_lib banner focus <player> <banner> five\|four\|path <ids>` | Sets their focus (ids comma separated) |
| `/fulkor_lib banner pull <player> <banner> <1-10>` | Pulls for them (pays their Wishes) |
| `/fulkor_lib banner pity <player> <banner>` | Their pity, guarantees and Path points on that banner's group |
| `/fulkor_lib banner history <player> <banner> [lines]` | Their last pulls (up to 180) |
| `/fulkor_lib banner reset <player>` | Clears their pity, focus and history |

A benched character's cooldown in `team info` stays at what it was when they left the field; the time spent on
the bench is taken off as soon as they swap back in.

---
