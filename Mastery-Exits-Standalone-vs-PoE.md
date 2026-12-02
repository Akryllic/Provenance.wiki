# Mastery Exits: Standalone vs. Paths of Empyrean

## In short

Every racial drawback in Provenance starts active on a new character yet gives you a clear way out through play. Native record conditions evaluate skill ranks, perks, active spells, and combat states in real time with zero Papyrus polling.

## How three-layer progression works

Provenance structures every racial weakness around three independent layers so early choices feel distinct without locking out any late-game build. At character creation, drawbacks apply at full strength; training the relevant skill or taking the matching perk cuts the penalty in half and then removes it permanently once mastered.

Some bloodlines also carry early accommodations that answer their weakness before mastery arrives. An Altmer under any Alteration armour spell or Restoration Ward cuts both vulnerabilities in half immediately; a Breton wielding a Bound Weapon ignores the low-Magicka weapon penalty, and robes with Mage Armour avoid the physical armour penalty altogether; a Bosmer shooting prey with Mark of the Horn bypasses the close-range melee penalty; a Khajiit wearing segmented or fur-lined heavy plate (Bonemold, Chitin, Nordic, or Orcish) unlocks the halve band early.

Peak combat states provide the third layer. Reaching `3` stacks of Sovngarde's Mettle shakes off a Nord's opening physical damage penalty and lifts the Health regeneration pause while in combat, even before armour conditioning is trained.

Two global toggles in `Provenance.ini` and the FLICK `Gameplay & Balance` tab govern the whole drawback system. Setting `DrawbackMastery = 0` disables skill and perk exits so every drawback stays at full strength—yet early accommodations like Altmer's Siphon, Breton's Bound Weapons, Nord's 3-stack Mettle, and Bosmer's Mark of the Horn still function. Setting `RacialDrawbacks = 0` turns off every racial drawback record condition and lifts Bosmer's Green Pact immediately (note: in the current plugin build, turning `RacialDrawbacks = 0` also pauses Nord's Thu'um Rekindled and Dunmer's Veloth's Pyre in the menu and DLL).

## Complete exit matrix (Standalone vs. Paths of Empyrean)

Standalone `Provenance.esp` uses vanilla skills and vanilla perks (`Conditioning`, `Matching Set`, `Quick Shot`, `Respite`, `Augmented Frost/Shock` rank 2). Installing the optional `Provenance - Paths of Empyrean.esp` patch re-routes those exit bands onto Paths of Empyrean's perk tree while keeping Bosmer's pure skill exits unchanged.

The table below lists every drawback, its early or peak bypass where one exists, and its exact Standalone and PoE mastery thresholds.

| Race | Drawback | Early / Peak Bypass | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|---|---|
| **Imperial** | Health & Stamina potions `-40%` at `>=50%` Health or Stamina (food excluded) | None | Overcome: **Alchemy 20** | Overcome: **White Witchery** (Alch 20) or **Long-Lasting** (Alch 45) |
| **Imperial** | Sneak attacks `-25%` damage | None | Overcome: **Sneak 50** | Overcome: **Sneak 50** |
| **Imperial** | Unmechanized bows draw `-20%` slower (crossbows excluded) | None | Overcome: **Archery 50** or **Quick Shot** (Archery 70) | Overcome: **Archery 50** or **Quick Shot** (Archery 25) |
| **Nord** | `+20%` physical damage taken at `>=85%` Health | Shaken off at **3 Mettle stacks** | Overcome: **Heavy Armour 20** or **Light Armour 25** | Overcome: **Bulwark** (HA 20) or **Battle Rush** (LA 25) |
| **Nord** | Health regen paused at `>=70%` Health | Lifted **in combat** at **3 Mettle stacks** | Overcome: **Conditioning** (HA 70) or **Matching Set** (LA 70) | Overcome: **Conditioning** (HA 70) or **Light Matching Set II** (LA 70) |
| **Nord** | `-15%` Magic Resistance | None | Overcome: **Heavy Armour 35**, **Light Armour 50**, or **Speech 30** | Overcome: **Reflective Carapace** (HA 35), **Elusive Zephyr** (LA 50), or **Dovahziil** (Speech 30) |
| **Breton** | Physical armour `-20%` Armour Rating (shields spared) | Robes (unarmoured) avoid the penalty | Halved (`-10%`): **LA 50** or **HA 50**<br>Overcome: **Matching Set** (LA 70 or HA 70) | Halved (`-10%`): **LA 50** or **HA 50**<br>Overcome: **Light Matching Set II** (LA 70) or **Heavy Matching Set II** (HA 70) |
| **Breton** | Physical weapons `-15%` damage below `50%` Magicka (unarmed spared) | Bypassed while holding any **Bound Weapon** | Overcome: **One-Handed 60** or **Block 60** | Overcome: **Weaving Dance** (1H 60) or **Conduit** (Block 60) |
| **Redguard** | Heavy Cuirass `+20%` incoming damaging spell magnitude | Wear non-heavy cuirass (boots/gauntlets/helm/shield spared) | Halved (`+10%`): **Heavy Armour 35**<br>Overcome: **Conditioning** (HA 70) | Halved (`+10%`): **Reflective Carapace** (HA 35)<br>Overcome: **Conditioning** (HA 70) |
| **Redguard** | Conjuration & Illusion spells `+25%` Magicka cost | None | Overcome per school: **Conjuration 50** / **Illusion 50** | Overcome per school: **Student: Conjuration II** (Conj 50) / **Student: Illusion II** (Illusion 50) |
| **Altmer** | `-25%` Magic Resistance & `+20%` physical damage taken below `25%` Magicka | **Siphon** halves both (`-12.5%` MR, `+10%` physical) while any Alteration armour spell or Ward is active | Overcome: **Alteration 40** | Overcome: **Magic Resistance** (Alt 40) or **Aetherial Shield** (Alt 55) |
| **Dunmer** | Frost & Shock Destruction spells `-30%` power & `-15%` Frost Resistance | None | Halved (`-15%` / `-7.5%`): **Augmented Frost II** or **Augmented Shock II** (Destr 60)<br>Overcome: **Destruction 60** | Halved (`-15%` / `-7.5%`): **Elementalist** (Destr 45) or **Augmented Frost / Shock II** (Destr 55)<br>Overcome: **Force of Nature** (Destr 60) |
| **Bosmer** | Unmarked close-range melee (`<=250` units) `-15%` (non-2H) / `-20%` (2H) | Bypassed against targets branded with **Mark of the Horn** | Halved (`-7.5%` / `-10%`): **1H 50** or **2H 50**<br>Overcome: **1H 75** or **2H 75** | Same as Standalone (pure skill gates; no PoE override needed) |
| **Bosmer** | Green Pact harvesting ban & `90 min` forbidden-food penalty | Configurable in FLICK / INI | `GreenPactMode`: `0` Block, `1` Allow with Penalty, `2` Off | Same as Standalone |
| **Orsimer** | Incoming Restoration healing spells/scrolls `-50%` (potions & Bloodthirst spared) & non-combat spells (Resto/Alt/Ill) `+15%` cost | None | Halved (`-25%` / `+7.5%`): **Restoration 50** or **Respite** (Resto 40)<br>Overcome: **Restoration 75** | Halved (`-25%` / `+7.5%`): **Restoration 50**, **Respite** (Resto 40), or **Paladin** (Resto 35)<br>Overcome: **Restoration 75** or **Urgency** (Resto 70) |
| **Khajiit** | Heavy Armour `-35%` AR (shields spared) & Heavy Cuirass `-25%` Stamina regen | Segmented/lined heavy cuirass (Bonemold, Chitin, Nordic, Orcish) unlocks early halve | Halved (`-17.5%` / `-12.5%`): **HA 50**, or **HA 25** in segmented heavy armour<br>Overcome: **Conditioning** (HA 70) | Halved (`-17.5%` / `-12.5%`): **Trainee: Heavy Armour II** (HA 50), or **Heavy Material Mastery** (HA 25) in segmented heavy armour<br>Overcome: **Conditioning** (HA 70) |
| **Khajiit** | Unblocked enemy power attacks `+15%` incoming damage | Blocking spares the penalty | Halved (`+7.5%`): **LA 50** or **HA 50**<br>Overcome: **LA 30** or **HA 20** | Halved (`+7.5%`): **LA 50** or **HA 50**<br>Overcome: **Quick Reflexes** (LA 30), **Evasive** (LA 90), or **Bulwark** (HA 20) |
| **Argonian** | `-25%` Frost Resistance | None | Halved (`-12.5%`): **LA 25**, **HA 25**, or **Restoration 40**<br>Overcome: **Conditioning** (HA 70) or **Matching Set** (LA 70) | Halved (`-12.5%`): **Light Material Mastery** (LA 25), **Heavy Material Mastery** (HA 25), or **Aurora Shield** (Resto 40)<br>Overcome: **Conditioning** (HA 70) or **Light Matching Set II** (LA 70) |
| **Argonian** | Stamina potions `-30%` effectiveness (food excluded) | None | Overcome: **Alchemy 45** | Overcome: **Long-Lasting** (Alch 45) |

Notice two edge cases in Standalone mode: Dunmer's `AugmentedFrost60` / `AugmentedShock60` perks unlock at vanilla `Destruction 60` (the same level `Destruction 60` overcomes the drawback), and Khajiit's Standalone unblocked power-attack exit overcomes at `LA 30` / `HA 20` before the `LA 50` / `HA 50` halve band applies. Under Paths of Empyrean, those perk prerequisites sit lower or on distinct branches, so every halve band activates naturally during progression.

## Appendix

All skill-rank conditions read **trained base skill** (`GetBaseActorValue`), so fortify-skill enchantments and potions never accidentally satisfy a mastery exit. Every drawback entry is mutually exclusive across bands so no penalty can double-apply when multiple halve exits are held simultaneously.

### Globals controlling drawback bands

| Editor ID | Local FormID (`Provenance.esp`) | Default | Meaning |
|---|---|---|---|
| `Apo_Prov_Core_RacialNegativesSetting` | `0x800` | `1.0` | `1` enables drawback bands; `0` disables all drawback bands and Green Pact enforcement. |
| `Apo_Prov_Core_DrawbackMasterySetting` | `0x801` | `1.0` | `1` enables skill/perk halve and overcome bands; `0` locks drawbacks to full strength (keyword bypasses like Altmer Siphon still apply). |

### Perk Editor IDs referenced by `Provenance - Paths of Empyrean.esp`

- **Alchemy:** `ISP_PERK_ALCH_WhiteWitchery` (20), `ISP_PERK_ALCH_LongLasting` (45)
- **Alteration:** `PoE_PERK_ALT_MagicResistance` (40), `PoE_PERK_ALT_AetherialShield` (55)
- **Block:** `PoE_PERK_BLOCK_Conduit` (60)
- **Conjuration:** `PoE_PERK_CON_StudentConjuration2` (50)
- **Destruction:** `PoE_PERK_DES_Elementalist` (45), `AugmentedFrost60` (55 in PoE), `AugmentedShock60` (55 in PoE), `PoE_PERK_DES_ForceOfNature` (60)
- **Heavy Armour:** `IWP_PERK_HARM_Bulwark` (20), `IWP_PERK_HARM_HeavyMaterialMastery` (25), `IWP_PERK_HARM_ReflectiveCarapace` (35), `IWP_PERK_HARM_Trainee2` (50), `IWP_PERK_HARM_HeavyMatchingSet2` (70), `Conditioning` (70)
- **Illusion:** `PoE_PERK_ILL_StudentIllusion2` (50)
- **Light Armour:** `PoE_PERK_LARM_BattleRush1` (25), `PoE_PERK_LARM_LightMaterialMastery` (25), `PoE_PERK_LARM_QuickReflexes` (30), `PoE_PERK_LARM_ElusiveZephyr` (50), `PoE_PERK_LARM_LightMatchingSet2` (70), `PoE_PERK_LARM_Evasive` (90)
- **One-Handed:** `PoE_PERK_1H_WeavingDance` (60)
- **Restoration:** `PoE_PERK_RES_Paladin` (35), `Respite` (40), `PoE_PERK_RES_AuroraShield` (40), `PoE_PERK_RES_Urgency` (70)
- **Speech:** `ISP_PERK_SPEECH_Dovahziil` (30)
- **Vanilla perks shared with Standalone:** `Conditioning`, `MatchingSet`, `MatchingSetHeavy`, `QuickShot`, `Respite`, `AugmentedFrost60`, `AugmentedShock60`
