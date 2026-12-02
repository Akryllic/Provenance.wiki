# Redguard — Ansei's Gambit

## In short

Ansei steel moves on breath and open footwork. Redguards fight in a one-handed sword stance that sharpens evasion, critical strikes, and dodge economy, waking the spirit-fire Shehai every third blade hit or combat dodge.

## Base stats and growth

Redguards have the highest base Stamina regeneration in the game (`4.50` living, `5.18` vampire) paired with a `10 / 5 / 15` level-up spread built for sustained blade pressure.

| Telemetry | Living (`RedguardRace`) | Vampire (`RedguardRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `110 / 80 / 120` (`310`) | `110 / 80 / 120` (`310`) |
| **Level-Up Spread (`Provenance.ini`)** | `+10 / +5 / +15` (`30`) | Inherits living (`+10 / +5 / +15`) |
| **Carry Weight** | `100` | `115` |
| **Regeneration (H / M / S)** | `0.42 / 1.15 / 4.50` | `0.19 / 1.73 / 5.18` |
| **Unarmed Damage / Reach** | `6` / `96` | `6` / `96` |
| **Height (Male / Female)** | `1.045` / `1.03` | `1.045` / `1.03` |
| **Major Skills (`+10`)** | One-Handed, Archery, Light Armour | One-Handed, Archery, Light Armour |
| **Minor Skills (`+5`)** | Smithing, Block, Speech | Smithing, Block, Speech |

## How it works

**Ansei's Gambit** activates whenever your right hand holds a **One-Handed Sword** paired with another One-Handed Sword, a One-Handed Dagger, or an empty off-hand (holding a shield, spell, axe, mace, or two-handed weapon leaves the stance). In stance, you gain a `10%` chance to evade incoming melee attacks completely, `+15%` Critical Chance with swords and paired daggers, and `25%` cheaper dodges when TK Dodge Addon (`DodgeCostModifier`) is installed.

Each blade strike (sword or dagger) or combat dodge (`TKDR_DodgeStart`) in stance advances the **Shehai** combo within a `4.0 s` window. Striking an enemy mid power attack or mid spell cast triggers **Wind-up Counter**, counting as `2` steps at once. Reaching `3` steps wakes the **Shehai** for `5 s` (combo building pauses while the buff burns): your swords and daggers gain `+25%` Critical Chance (stacking with Gambit's `+15%` for `+40%` total), `+15%` attack damage, and `35%` enemy armour penetration. A `0.25 s` dual-wield blow gap ensures one twin swing does not count twice.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Ansei's Gambit Stance** | Right hand = 1H Sword; Left hand = empty, 1H Sword, or 1H Dagger | `10%` melee evasion; `+15%` Critical Chance (swords/daggers); `-25%` dodge Stamina cost (with TK Dodge Addon). |
| **Shehai Awakening** | `3` blade strikes or combat dodges in stance within `4.0 s` (`+2` vs. enemy power attack or spell cast) | Lasts `5 s`: `+25%` Critical Chance, `+15%` attack damage, and `35%` armour penetration on swords and daggers. |

## Drawbacks and mastery exits

Enclosed Heavy Armour disrupts Ansei footwork and conducts hostile spell damage—only a **Heavy Cuirass** triggers this penalty (heavy boots, gauntlets, helms, or shields alone do not, and beneficial healing spells are untouched). Shunned schools of Conjuration and Illusion also cost `25%` more Magicka until mastered individually.

| Drawback | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|
| **Heavy Cuirass spell vulnerability:** `+20%` incoming damaging spell magnitude while wearing a Heavy Cuirass (Fire/Frost/Shock in Standalone; all 9 PoE/Lost Grimoire damage keywords in PoE patch; heals spared). | Halved (`+10%`): **Heavy Armour 35**.<br>Overcome: **Conditioning** (HA 70). | Halved (`+10%`): **Reflective Carapace** (HA 35).<br>Overcome: **Conditioning** (HA 70). |
| **Conjuration cost:** `+25%` Magicka cost. | Overcome at **Conjuration 50**. | Overcome with **Student: Conjuration II** (Conjuration 50). |
| **Illusion cost:** `+25%` Magicka cost. | Overcome at **Illusion 50**. | Overcome with **Student: Illusion II** (Illusion 50). |

## Configuration

| Key (`Provenance.ini` `[Settings]`) | Default | Range | Effect |
|---|---:|---|---|
| `ShehaiHits` | `3` | `2–6` | Blade strikes or combat dodges in stance needed to wake Shehai. |
| `ShehaiWindow` | `4.0` | `1.0–10.0` | Seconds between steps before the combo resets. |
| `ShehaiGap` | `0.25` | `0.0–1.0` | Minimum seconds between two blade hits that both count toward Shehai. |

## Appendix

- **FormID block (`Provenance.esp`):** `0xC80` `Apo_Prov_Redguard_Ab`, `0xC81` `GambitEffect` (player-only), `0xC82` `Apo_Prov_Redguard_GambitPerk`, `0xC83` `Apo_Prov_Redguard_ShehaiSpell` (`5 s`, `SPIT 0x200000`), `0xC84` `Apo_Prov_Redguard_ShehaiEffect`.
- **AVG usage:** No custom counter in `Provenance_AVG.toml`; optionally resolves `DodgeCostModifier` by name and sets base value `0.75` in stance / `1.0` out of stance (`src/races/Redguard.cpp`), including a one-shot `g_pendingLoadSync` check once `Is3DLoaded()` settles on save load.
- **Entry points (`Apo_Prov_Redguard_GambitPerk`):** `EP 36 ModIncomingDamage` (`0.0` on `GetRandomPercent <= 10`, `Right == 1`, `Left <= 2`, non-bow), `EP 1 CalculateMyCriticalHitChance` (`Add Value 15` in stance; `Add Value 25` under Shehai), `EP 35 ModAttackDamage` (`1.15` under Shehai), `EP 37 ModTargetDamageResistance` (`0.65` under Shehai), `EP 41 ModIncomingSpellMagnitude` (`1.2` / `1.1` on Heavy Cuirass + damaging spell keywords), `EP 38 ModSpellCost` (`1.25` Conjuration / Illusion).
- **PoE patch keyword contract (`Provenance - Paths of Empyrean.esp`):** uses `SF_K_ArmorCuirassHeavy` and all 9 damage keywords (`MagicDamageFire/Frost/Shock`, `GRIM_K_MagicDamageDisease/Kinetic/Poison/Sun`, `MAG_MagicDamagePoison/Sun`).
