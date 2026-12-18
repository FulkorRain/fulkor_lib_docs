# Part C: parties and your own party type

Parties are shared groups (up to 4 for Genshin). They're how players do domains together.

## C1. Give players a party system
Every player who should use parties needs the power `fulkor_lib:party_info` (put it in their origin):
```json
{ "type": "fulkor_lib:party_info", "party_type": "genshin" }
```
`party_type`: `genshin` (4 players, can do domains) or `basic` (add `"party_size": 2..10`), or your own (C3).
Different types never mix.

## C2. Use it

- `/fulkor_lib party create`, `invite <player>` (they click [Accept]), `list`, `leave`, `kick <name>`,
  `edit ally_pvp false` (default: members can't hurt each other).
- Domains together: the leader runs `/fulkor_lib domain start my_pack:ice_trial`; everyone else clicks [Accept]
  within 30 s; the party goes in together. If the leader leaves the domain, everyone leaves.
- In powers: `fulkor_lib:in_party`, `same_party`, `party_size`, `origin_in_party`, `power_in_party` (conditions) and
  `fulkor_lib:action_on_party` (do something to every member). See the reference, section "Parties".

## C3. Make your own party type

1. Make `data/my_pack/fulkor_lib/party_type/raid.json` in your datapack:
   ```json
   { "max_size": 8, "custom_size": false, "domains": false }
   ```
   - `max_size`: the party size (2 to 64). With `"custom_size": true` it's the most a player's `party_size` may ask
     for, and each creator's `party_size` decides their party's size.
   - `domains`: `true` lets players of this type start domains and do them as a party.
2. Give the players `{ "type": "fulkor_lib:party_info", "party_type": "my_pack:raid" }`.
3. `/reload`. Players with `my_pack:raid` can only party with other `my_pack:raid` players.

The built-in `genshin` and `basic` are the same kind of file (`data/fulkor_lib/fulkor_lib/party_type/`), so a
datapack can change them too.

---
