# Khajiit — Rhythm of Jone and Jode

## In short

Coiled restraint snapping into claw, blade, step. Khajiit thrive in shadow with swift sneak attacks and Pounce bursts, then carry Lunar Rhythm into open combat to bleed foes and rupture them with Artery Rend.

## Base stats and growth

Khajiit lead the roster in base Stamina (`125`) and unarmed claw damage (`15`), backed by strong Stamina regeneration (`4.00` living, `4.60` vampire) and a `10 / 5 / 15` level-up spread.

| Telemetry | Living (`KhajiitRace`) | Vampire (`KhajiitRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `95 / 90 / 125` (`310`) | `95 / 90 / 125` (`310`) |
| **Level-Up Spread (`Provenance.ini`)** | `+10 / +5 / +15` (`30`) | Inherits living (`+10 / +5 / +15`) |
| **Carry Weight** | `90` | `105` |
| **Regeneration (H / M / S)** | `0.35 / 0.95 / 4.00` | `0.16 / 1.43 / 4.60` |
| **Unarmed Damage / Reach** | `15` / `92` | `15` / `92` |
| **Height (Male / Female)** | `0.98` / `0.945` | `0.98` / `0.945` |
| **Major Skills (`+10`)** | One-Handed, Lockpicking, Sneak | One-Handed, Lockpicking, Sneak |
| **Minor Skills (`+5`)** | Archery, Light Armour, Pickpocket | Archery, Light Armour, Pickpocket |

## How it works

Khajiit carry `15` base unarmed damage, `70%` Poison Resistance, `70%` Disease Resistance, and **unbreakable lockpicks** at all times.

Under **Jone's Shadow** (sneaking), you move `15%` faster, deal `35%` more sneak attack damage, and pickpocket `20%` more reliably. Landing any stealth strike fires **Jone's Pounce**: `+20%` movement speed for `4 s` and `+3` immediate stacks of Lunar Rhythm.

Under **Jode's Fury** (open combat), every unarmed, dagger, or one-handed weapon strike—and every combat dodge (`TKDR_DodgeStart`)—builds `1` **Lunar Rhythm** stack up to `5` stacks (`+4%` Critical Chance and `+4%` attack damage per stack on unarmed, dagger, and one-handed weapons, up to `+20%` each; cools out of combat after `3.0 s` at `1` stack per `1.5 s`). Unblocked claw (unarmed) and dagger hits inflict a refreshing **Bleed** (`5` damage/s for `5 s`, `25` total).

At `5` stacks, landing a **power attack** or a **roll-strike** (within `2.0 s` after a dodge) against a bleeding enemy (either Khajiit Bleed or a Paths of Empyrean bleed) triggers **Artery Rend**: stacks spend `5 -> 0`, dealing instant burst damage equal to `25%` of your current Stamina, restoring `25` Stamina, and staggering the target while leaving Bleed ticking. Both stealth kills and Artery Rend kills trigger **Onryo Dread**, cutting nearby enemies' attack damage within `15 ft` by `15%` for `4 s`.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Innate Traits** | Always active | `15` unarmed damage; `70%` Poison & Disease Resistance; unbreakable lockpicks. |
| **Jone's Shadow & Pounce** | Sneaking / stealth strike | `+15%` sneak speed, `+35%` sneak attack damage, `+20%` pickpocket chance; stealth strikes grant `4 s` `+20%` speed & `+3` Lunar Rhythm stacks. |
| **Lunar Rhythm & Bleed** | Unarmed / dagger / 1H strike or combat dodge | Up to `5` stacks (`+4%` Crit Chance & `+4%` attack damage each); unblocked claws/daggers apply `5/s × 5 s` Bleed. |
| **Artery Rend** | Power attack or roll-strike (`<=2.0 s` post-dodge) at `5` stacks vs. bleeding foe | Spends `5 -> 0`; burst damage `= 25%` current Stamina, `+25` Stamina restored, target staggered. |
| **Onryo Dread** | Stealth kill or Artery Rend kill | Hostiles within `15 ft` suffer `-15%` attack damage for `4 s`. |

## Drawbacks and mastery exits

Rigid Heavy Armour compresses Khajiit fur and joints—cutting Heavy Armour Rating by `35%` (physical shields spared) and slowing Stamina regeneration by `25%` while wearing a Heavy Cuirass. Unblocked enemy power attacks also deal `15%` more damage to your light frame. Segmented or fur-lined heavy armour (**Bonemold, Chitin, Nordic, or Orcish**) lets you halve the Heavy Armour penalty early.

| Drawback | Early / Peak Bypass | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|---|
| **Heavy Armour bulk (`-35%` AR, shields spared) & Heavy Cuirass Stamina regen (`-25%`).** | Segmented/lined heavy cuirass (Bonemold, Chitin, Nordic, Orcish) unlocks early halve. | Halved (`-17.5%` AR / `-12.5%` regen): **Heavy Armour 50**, or **HA 25** in segmented heavy armour.<br>Overcome: **Conditioning** (HA 70). | Halved: **Trainee: Heavy Armour II** (HA 50), or **Heavy Material Mastery** (HA 25) in segmented heavy armour.<br>Overcome: **Conditioning** (HA 70). |
| **Unblocked enemy power attacks:** `+15%` incoming damage. | Blocking avoids the penalty. | Halved (`+7.5%`): **LA 50** or **HA 50**.<br>Overcome: **LA 30** or **HA 20**. | Halved (`+7.5%`): **LA 50** or **HA 50**.<br>Overcome: **Quick Reflexes** (LA 30), **Evasive** (LA 90), or **Bulwark** (HA 20). |

## Configuration

Khajiit uses the shared `[Settings]` toggles (`RacialDrawbacks`, `DrawbackMastery`) and `[KhajiitRace]` level-up spread (`Health = 10`, `Magicka = 5`, `Stamina = 15`) in `Data/SKSE/Plugins/Provenance.ini`. See [INI and AVG Reference](INI-and-AVG-Reference.md).

## Appendix

- **FormID block (`Provenance.esp`):** `0xB00` `Apo_Prov_Khajiit_Ab`, `0xB01` `RhythmEffect` (player-only), `0xB02` `Apo_Prov_Khajiit_RhythmPerk`, `0xB03–0xB04` `PoisonResistEffect`/`DiseaseResistEffect` (`70`), `0xB05` `ShadowSpeedEffect` (`+15` SpeedMult while `IsSneaking`), `0xB06` `StaminaRegenEffect` (`-25` / `-12.5` StaminaRateMult), `0xB07–0xB08` `PounceSpell` (`+20` SpeedMult `4 s`, `SPIT 0x200000`), `0xB09–0xB0A` `BleedSpell` (`5/s` for `5 s`, Recover OFF, `SPIT 0x200000`), `0xB0B–0xB10` `ArteryRendSelfSpell` (`+25` Stamina), `ArteryRendDamageSpell` (magnitude overridden to `25%` current Stamina), and `ArteryRendStaggerSpell` (separate `Stagger` archetype so magnitude override never scales stagger).
- **AVG counter:** `Apo_LunarRhythmStacks` aliased to `Variable08` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Entry points (`Apo_Prov_Khajiit_RhythmPerk`):** `EP 65 MakeLockpicksUnbreakable` (`Set Value 1`), `EP 18 ModSneakAttackMult` (`1.35`), `EP 56 ModPickpocketChance` (`Add Value 20`), `EP 1 CalculateMyCriticalHitChance` (`Add Value 4..20`), `EP 35 ModAttackDamage` (`1.04..1.20`), `EP 85 ModArmorRating` (`0.65` / `0.825` on `ArmorHeavy`, `ArmorShield == 0`), `EP 36 ModIncomingDamage` (`1.15` / `1.075` when `IsBlocking == 0` & attacker `IsPowerAttacking == 1`).
- **Runtime logic (`src/races/Khajiit.cpp`):** `ROLL_STRIKE_WINDOW = 2.0 s`, `BLOW_PAIR_WINDOW = 0.25 s` (pairs `TESHitEvent` and `TESDeathEvent` in either arrival order for one-shot stealth kills and Artery Rend kills), optional `PoE_K_WeapBleed` keyword check for Artery Rend target eligibility.
