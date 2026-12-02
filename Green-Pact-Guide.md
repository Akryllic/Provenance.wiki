# Green Pact Guide

## In short

Valenwood's pact follows a Bosmer even into Skyrim: no plant harvested, no timber felled, and no plant food eaten without consequence. Provenance enforces the oath natively in C++ beneath Skyrim's activation path, replacing the crosshair prompt before you press Activate.

## How the Green Pact works

Whenever an oath-bound actor looks at a forbidden plant, tree, chopping block, or sawmill in default mode, Provenance swaps the crosshair action line to `"The Green Pact forbids you this."` and removes the Activate button cue. Pressing Activate anyway is intercepted before Skyrim harvests the item or starts the woodchopping animation, avoiding scripts or perk-activation conflicts.

Enforcement applies to both the player and any Bosmer NPC or follower whose race carries the `GreenPact` keyword (`WoodElfRace` and `WoodElfRaceVampire`), so Bosmer followers cannot be ordered to chop wood or harvest flora on your behalf while the oath is active.

Eating any forbidden plant-based food cannot be blocked before consumption; instead, consuming an item on the forbidden food list immediately applies **Green Pact Broken** for `90 minutes` (`5400 seconds`), reducing the magnitude of all food effects (both cooked and raw) to `0` while leaving alchemy potions unaffected.

## The three Green Pact modes

Switch modes at any time from the FLICK `Gameplay & Balance` tab (`F7`) or via `GreenPactMode` in `Data/SKSE/Plugins/Provenance.ini`:

| Mode | INI Value | Harvesting & Woodcutting | Forbidden Food Penalty |
|---|---|---|---|
| **Block Harvesting** (default) | `0` | Refuses activation and replaces the crosshair prompt. When `[GreenPact] bCastPenaltySpell = 1` (the shipped INI default), attempting a refused harvest also applies **Green Pact Broken** (`90 min`); set `bCastPenaltySpell = 0` to refuse silently without casting the penalty. | Active (`90 min` **Green Pact Broken** on eating forbidden plant foods). |
| **Allow with Penalty Spell** | `1` | Lets the harvest or woodcutting proceed, yet immediately casts **Green Pact Broken** (`90 min`) on every forbidden harvest regardless of notification cooldown. | Active (`90 min` **Green Pact Broken**). |
| **Off** | `2` | Lifts all harvesting and woodcutting restrictions. | Lifts the forbidden-food penalty and immediately dispels any active **Green Pact Broken** effect. |

Turning `RacialDrawbacks = 0` also disables Green Pact enforcement and immediately dispels any active **Green Pact Broken** effect, while keeping the rest of Bosmer's archery and Mark of the Horn kit intact.

## What counts as forbidden

Provenance evaluates five layers when checking whether an object violates the pact:

1. **Forbidden plants (`32` forms):** vanilla harvestable crops and wild flora trees (`TreeFloraMountainFlower*`, `TreeFloraWheat01`, `TreeFloraCabbage01`, `TreeFloraDeathBell*`, `TreeFloraNightshade*`, `TreeFloraSnowberry*`, `TreeFloraHangingMoss*`, `TreeGourdCluster01`, and siblings) plus `TreeFloraNirnroot01` and `TreeFloraNirnrootRed01` (`ACTI`).
2. **Forbidden trees (`51` forms):** Skyrim pine, snow pine, dead pine, and aspen trees (`36`) plus Solstheim ash pines (`15`).
3. **Woodcutting Tweaks integration (optional):** if `Woodcutting Tweaks.esp` is installed and `bUseChoppableTreeList = 1`, every tree on `ANDR_ChoppableTreeList` is blocked automatically.
4. **Forbidden produce (`45` forms + AE runtime check):** any flora or tree whose harvested produce item is `Firewood01` or one of `44` plant, mushroom, root, hive, or barnacle alchemy ingredients (`Skyrim.esm`, `Dawnguard.esm`, `Dragonborn.esm`), plus `RP_AloeVeraLeaves01` resolved by Editor ID at runtime when AE's `_ResourcePack.esl` is present.
5. **Extra furniture and activators (`[GreenPact] ExtraForbiddenForms`):** defaults to `WoodChoppingBlock`, `WoodChoppingBlockSnow`, `DLC2WoodChoppingBlockAsh`, and `ResourceObjectSawmill`. You can add modded chopping blocks, sawmills, or flora base forms by Editor ID in the INI without touching the plugin.

Forbidden plant-based foods (`25` items) cover apples, bread, braided bread, garlic bread, potato bread, apple dumplings, cabbages, carrots, gourds, leeks, grilled leeks, pies, potatoes, baked potatoes, tomatoes, vegetable/cabbage/potato/tomato soups, apple cabbage stew, soul husks, and ash yams. Pure meat, fish, cheese, eggs, alcohol, and alchemy potions remain allowed.

## Configuration

All Green Pact options live in `Data/SKSE/Plugins/Provenance.ini`:

```ini
[Settings]
GreenPactMode = 0

[GreenPact]
bUseChoppableTreeList = 1
bCastPenaltySpell = 1
fNotifyCooldown = 4.0
ExtraForbiddenForms = WoodChoppingBlock, WoodChoppingBlockSnow, DLC2WoodChoppingBlockAsh, ResourceObjectSawmill
```

To inspect any object in the world live, look at it in game, press `F7`, and open **Provenance → Diagnostics → Crosshair (Green Pact Inspector)**. It prints the target's base FormID, FormType, produce item, which list matched, and whether the current settings would refuse or allow it.

## Appendix

### FormIDs and Editor IDs (`Provenance.esp`)

| Form | Local FormID | Editor ID | Notes |
|---|---|---|---|
| `KYWD` | `0xD0C` | `GreenPact` | Added to `WoodElfRace` and `WoodElfRaceVampire`; binds Bosmer followers and NPCs. |
| `PERK` | `0xD02` | `Apo_Prov_Bosmer_GreenPactPerk` | Player-only racial perk checked alongside `GreenPact` keyword. |
| `SPEL` | `0xD08` | `Apo_Prov_Bosmer_OathPenaltySpell` | `5400 s` self spell (`SPIT 0x200000` No Absorb/Reflect) applying `Apo_Prov_Bosmer_OathPenaltyPerk`. |
| `MGEF` | `0xD09` | `Apo_Prov_Bosmer_OathPenaltyEffect` | Script archetype applying `0xD0A`; visible in Active Effects. |
| `PERK` | `0xD0A` | `Apo_Prov_Bosmer_OathPenaltyPerk` | `EP 29 ModSpellMagnitude` `MultiplyValue 0` on `VendorItemFood` OR `VendorItemFoodRaw` when `Apo_Prov_Core_RacialNegativesSetting == 1`. |
| `MESG` | `0xD0B` | `Apo_Prov_Bosmer_OathBrokenMsg` | `"The Green Pact forbids you this."` (fallback string in code if missing). |
| `FLST` | `0xD0D` | `Apo_Prov_Bosmer_ForbiddenPlantsList` | `32` forbidden plant base forms (`30` `TREE` + `2` Nirnroot `ACTI`). |
| `FLST` | `0xD0E` | `Apo_Prov_Bosmer_ForbiddenTreesList` | `51` `TREE` records (`36` Skyrim + `15` Dragonborn). |
| `FLST` | `0xD0F` | `Apo_Prov_Bosmer_ForbiddenIngredientsList` | `45` produce forms (`Firewood01` + `44` `INGR`). |
| `FLST` | `0xD10` | `Apo_Prov_Bosmer_VeggieFoodsList` | `25` `ALCH` plant-based food items. |

### SKSE hooks (`src/GreenPact.cpp`)

| Target | Hook Type | 1.5.97 (SE) | 1.6.1170 & 1.7.104 (AE) | Purpose |
|---|---|---|---|---|
| `TESFlora::Activate` | vfunc `0x37` (`VTABLE[0]`) | CommonLib vtable | CommonLib vtable | Intercepts flora harvesting and checks `produceItem`. |
| `TESObjectTREE::Activate` | vfunc `0x37` (`VTABLE[0]`) | CommonLib vtable | CommonLib vtable | Intercepts tree harvesting/chopping and checks `produceItem`. |
| `TESObjectACTI::Activate` | vfunc `0x37` (`VTABLE[0]`) | CommonLib vtable | CommonLib vtable | Intercepts forbidden activators. |
| `TESFurniture::Activate` | vfunc `0x37` (`VTABLE[0]`) | CommonLib vtable | CommonLib vtable | Intercepts woodchopping blocks and sawmills. |
| Crosshair `HUDData` dispatch | `write_call<5>` | `39535 + 0x289` | `40621 + 0x280` | Rewrites prompt line to refusal text and switches `HUDData::type` to `kSetCrosshairTargetTextOnly`; chains behind existing HUD hooks (`Styyx1/ImmersiveActivate/src/Manager.cpp:38-117`). |
