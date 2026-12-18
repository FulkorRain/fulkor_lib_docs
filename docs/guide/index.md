# Fulkor Lib: making domains, artifact sets and party types, step by step

This guide goes from an empty folder to a working domain and a working artifact set. Every field is explained in
[DATAPACK_REFERENCE.md](../datapack/index.md) (section 13 Artifacts, section 20 Domains); this guide is the "what
do I click and where does the file go" version.

Everywhere below, `my_pack` is your namespace (lowercase, no spaces) and the names (`ice_room`, `my_set`...) are
yours to pick.

---

## 0. The two packs

| Pack | Holds | Goes in |
|---|---|---|
| Datapack | domains, artifact sets, structures, powers (server data) | `<world>/datapacks/my_pack/` (or the server's world) |
| Resource pack | artifact looks (textures and models) | `.minecraft/resourcepacks/my_pack_resources/` (every player who should see them) |

A datapack folder:
```
my_pack/
  pack.mcmeta
  data/my_pack/
    structure/domain/arena.nbt               a domain room (step A2)
    fulkor_lib/domain/ice_trial.json         the domain (step A4)
    fulkor_lib/artifact_set/my_set.json      an artifact set (part B)
    powers/artifacts/my_set_four.json        a set bonus power (part B)
```
`pack.mcmeta` of the datapack (1.21.1):
```json
{ "pack": { "pack_format": 48, "description": "My domains and artifacts" } }
```
A resource pack folder:
```
my_pack_resources/
  pack.mcmeta                                { "pack": { "pack_format": 34, "description": "My artifact looks" } }
  assets/my_pack/
    textures/item/artifact/my_set/flower.png (plume, sands, goblet, circlet)
    models/item/artifact/my_set/flower.json  (one per piece)
```
After changing a datapack: `/reload`. After changing a resource pack: F3+T.

---
