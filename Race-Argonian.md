# Argonian — Hist-Sap Surge

## In short

Rain wakes the scales; venom answers the wound. Argonians recover Health on every beneficial potion, move and mend faster in water or rain, stack Hist-Sap Surge from venom, Restoration, and flanking strikes into Corrosive Venom, and purge toxins when pushed near death.

## Base stats and growth

Argonians open with the highest natural Health regeneration (`0.62` living, `0.28` vampire), sturdy Stamina (`120`), and a `10 / 5 / 15` level-up spread built for attrition skirmishers, alchemists, and poison/Restoration hybrids.

| Telemetry | Living (`ArgonianRace`) | Vampire (`ArgonianRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `105 / 90 / 120` (`315`) | `105 / 90 / 120` (`315`) |
| **Level-Up Spread (`Provenance.ini`)** | `+10 / +5 / +15` (`30`) | Inherits living (`+10 / +5 / +15`) |
| **Carry Weight** | `100` | `115` |
| **Regeneration (H / M / S)** | `0.62 / 1.45 / 2.40` | `0.28 / 2.18 / 2.76` |
| **Unarmed Damage / Reach** | `8` / `97` | `8` / `97` |
| **Height (Male / Female)** | `1.06` / `1.045` | `1.06` / `1.045` |
| **Major Skills (`+10`)** | Light Armour, Alchemy, Restoration | Light Armour, Alchemy, Restoration |
| **Minor Skills (`+5`)** | Lockpicking, Sneak, Alteration | Lockpicking, Sneak, Alteration |

## How it works

Argonians breathe underwater, carry `75%` Poison Resistance and `75%` Disease Resistance, and recover `30` Health immediately whenever they drink any beneficial potion (`VendorItemPotion`, excluding food and poisons). Under **Marsh-Born**, swimming or fighting outdoors in the rain grants `+20%` movement speed and `+25%` Health and Stamina regeneration (mutually exclusive conditions ensure swimming in the rain never double-stacks).

Applying poison with a weapon, landing a harmful poison effect, casting a Restoration, Poison, or Disease spell, or landing a flanking hit (`>=90°` off the enemy's facing direction) builds **Hist-Sap Surge** up to `4` stacks (`+5%` Restoration and harmful poison potency plus `+2` Health and `+2` Stamina per second per stack, reaching `+20%` potency and `+8/s` Health and Stamina at `4` stacks; cools out of combat after `3.0 s` at `1` stack every `1.5 s`).

At `4` stacks, your next power attack, bash, or hostile spell spends the stack on **Corrosive Venom**, coating the target for `6 s`: `-20%` Poison Resistance, `-167` Armour Rating (equivalent to `-20%` physical damage reduction at vanilla armour scaling), and `5` Poison damage per second.

Whenever your Health drops below `30%`, your Health regeneration triples (`+200%` Heal Rate Mult) and all incoming healing spells and Health potions are `30%` stronger. Once per fight below `30%` Health (re-arming after `30 s` out of combat), **Hist Awakening** purges every active poison and contracted disease—stripping disease spells cleanly so they do not return on reload.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Innate Traits & Hist Potion** | Always active / drinking any beneficial potion | Waterbreathing; `75%` Poison & Disease Resistance; `+30` Health on every beneficial potion. |
| **Marsh-Born** | Swimming, or outdoors in rain | `+20%` movement speed & `+25%` Health and Stamina regeneration. |
| **Hist-Sap Surge** | Poisoned hit, Restoration/Poison/Disease cast, or flanking hit (`>=90°`) | Up to `4` stacks; `+5%` Restoration & poison potency and `+2` Health & Stamina/s per stack (`+20%` & `+8/s` max). |
| **Corrosive Venom** | Power attack, bash, or hostile spell at `4` stacks | Spends `4 -> 0`; target takes `-20%` Poison Resist, `-167` AR, and `5` Poison/s for `6 s`. |
| **Hist Crisis & Purge** | `<30%` Health (Purge once per fight) | Continuous tripled Health regen & `+30%` healing received below `30%` Health; once per fight purges all poisons and contracted diseases. |

## Drawbacks and mastery exits

Cold blood leaves Argonians vulnerable to Frost (`-25%` Frost Resistance) and cuts Stamina potion effectiveness by `30%` (food excluded) until insulated armour and alchemical conditioning are mastered.

| Drawback | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|
| **Frost weakness:** `-25%` Frost Resistance. | Halved (`-12.5%`): **Light Armour 25**, **Heavy Armour 25**, or **Restoration 40**.<br>Overcome: **Conditioning** (HA 70) or **Matching Set** (LA 70). | Halved (`-12.5%`): **Light Material Mastery** (LA 25), **Heavy Material Mastery** (HA 25), or **Aurora Shield** (Resto 40).<br>Overcome: **Conditioning** (HA 70) or **Light Matching Set II** (LA 70). |
| **Stamina potions:** `-30%` effectiveness (food excluded). | Overcome at **Alchemy 45**. | Overcome with **Long-Lasting** (Alchemy 45). |

## Configuration

Argonian uses the shared `[Settings]` toggles (`RacialDrawbacks`, `DrawbackMastery`) and `[ArgonianRace]` level-up spread (`Health = 10`, `Magicka = 5`, `Stamina = 15`) in `Data/SKSE/Plugins/Provenance.ini`. See [INI and AVG Reference](INI-and-AVG-Reference.md).

## Appendix

- **FormID block (`Provenance.esp`):** `0x900` `Apo_Prov_Argonian_Ab`, `0x901` `HistSapEffect` (player-only), `0x902` `Apo_Prov_Argonian_HistSapPerk`, `0x903–0x905` Marsh-Born Speed/HealthRegen/StaminaRegen (`+20` / `+25` / `+25`), `0x906–0x907` Hist-Sap flat Health/Stamina/s (`Recover OFF`, `2/4/6/8`), `0x908` CrisisRegen (`+200` HealRateMult `<30%` HP), `0x909` FrostWeakness (`-25` / `-12.5` ResistFrost), `0x90A–0x90B` `PotionHealSpell` (`+30` Health, `SPIT 0x200000`), `0x90C–0x90F` `CorrosiveVenomSpell` (`-20` PoisonResist, `-167` DR, `5` Poison/s for `6 s`, `SPIT 0x200000`), `0x910–0x913` `CrisisPurgeSpell` (CureDisease, CurePoison, `6 s` HUD pulse marker). Overrides `RaceArgonianResistDisease` (`00104ACF`) to `75%` Disease & `75%` Poison Resistance.
- **AVG counter:** `Apo_HistSapStacks` aliased to `Variable04` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Entry points (`Apo_Prov_Argonian_HistSapPerk`):** `EP 29 ModSpellMagnitude` (`1.05..1.20` Restoration OR `MagicAlchHarmful`), `EP 41 ModIncomingSpellMagnitude` (`1.3` Restore Health `<30%` HP; `0.7` Stamina potions excluding `VendorItemFood`/`VendorItemFoodRaw`).
- **Runtime logic (`src/races/Argonian.cpp`):** `DispelPoisonsAndDiseases` dispels hostile poison/disease active effects and calls `Actor::RemoveSpell` on contracted `kDisease` spells in both active effects and `addedSpells`; `FLANK_ANGLE_DEG = 90.0°`; `SURGE_DEDUP_GAP = 0.25 s`.
