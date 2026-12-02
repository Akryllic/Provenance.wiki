# Altmer — Aetherial Resonance

## In short

A vessel deep enough to amplify every cast conducts hostile magic just as fiercely. Altmer start with `+100` bonus Magicka (`230` effective), scale spell power off reserve fullness, and discharge supercharged Convergence casts every fifth spell.

## Base stats and growth

Altmer hold the highest starting Magicka (`130` base + `100` from their innate Vessel = `230`), the fastest Magicka regeneration (`2.80` living, `4.20` vampire), the tallest reach (`101`), and a `5 / 20 / 5` level-up spread.

| Telemetry | Living (`HighElfRace`) | Vampire (`HighElfRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `90 / 130 (+100 Vessel = 230) / 90` (`310` base) | `90 / 130 (+100 Vessel = 230) / 90` (`310` base) |
| **Level-Up Spread (`Provenance.ini`)** | `+5 / +20 / +5` (`30`) | Inherits living (`+5 / +20 / +5`) |
| **Carry Weight** | `90` | `105` |
| **Regeneration (H / M / S)** | `0.33 / 2.80 / 1.85` | `0.15 / 4.20 / 2.13` |
| **Unarmed Damage / Reach** | `3` / `101` | `3` / `101` |
| **Height (Male / Female)** | `1.16` / `1.12` | `1.16` / `1.12` |
| **Major Skills (`+10`)** | Destruction, Enchanting, Illusion | Destruction, Enchanting, Illusion |
| **Minor Skills (`+5`)** | Conjuration, Alteration, Restoration | Conjuration, Alteration, Restoration |

## How it works

Your innate Vessel adds `+100` maximum Magicka and ties the potency of all five magic schools directly to your current Magicka percentage: `+25%` at `75%` or above, `+10%` from `50%` to `74%`, normal from `25%` to `49%`, and `-15%` below `25%`. When playing with **Paths of Empyrean** and its Blood Mage ritual active, Vessel fullness automatically switches to read your **Health percentage** instead.

Every spell, staff, or scroll cast in the five magic schools weaves `1` stack of **Aetherial Resonance** (up to `5` stacks, cooling out of combat after `3.0 s` at `1` stack per `1.5 s`). At `5` stacks, a **dual-cast spell**, **staff cast**, or **bound-weapon power attack** triggers **Aetherial Convergence**: stacks reset to `0`, the cast gains `+25%` magnitude and `+25%` duration (for a bound-weapon power attack, a `6 s` carry-over window arms your next spell cast), and if your Magicka is above `25%` you recover `40` Magicka immediately to stay in the upper Vessel bands.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Aetherial Vessel** | Always active | `+100` max Magicka (`230` effective starting); five-school spell magnitude scales `+25%` (`>=75%`), `+10%` (`50–74%`), `0%` (`25–49%`), `-15%` (`<25%`). Reads Health % under PoE Blood Ritual. |
| **Aetherial Resonance** | Cast any spell, staff, or scroll in the 5 schools | Builds `1` stack (max `5`). |
| **Aetherial Convergence** | Dual-cast, staff cast, or bound-weapon power attack at `5` stacks | Spends `5 -> 0`; `+25%` spell magnitude & duration; refunds `+40` Magicka when above `25%` Magicka. |

## Drawbacks and mastery exits

Radiant blood drops Magic Resistance by `25%` and leaves you taking `20%` more physical damage whenever drained below `25%` Magicka. Maintaining any Alteration armour spell (Oakflesh through Dragonhide) or any Restoration Ward forms an immediate arcane **Siphon** that cuts both vulnerabilities in half (`-12.5%` Magic Resistance, `+10%` physical damage), even if `DrawbackMastery = 0`.

| Drawback | Early / Peak Bypass | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|---|
| **Magic vulnerability (`-25%` MR) & drained fragility (`+20%` physical damage taken below `25%` Magicka).** | **Siphon** halves both (`-12.5%` MR, `+10%` physical) while any Alteration armour spell or Restoration Ward is active. | Overcome at **Alteration 40**. | Overcome with **Magic Resistance** (Alteration 40) or **Aetherial Shield** (Alteration 55). |

## Configuration

Altmer uses the shared `[Settings]` toggles (`RacialDrawbacks`, `DrawbackMastery`) and `[HighElfRace]` level-up spread (`Health = 5`, `Magicka = 20`, `Stamina = 5`) in `Data/SKSE/Plugins/Provenance.ini`. See [INI and AVG Reference](INI-and-AVG-Reference.md).

## Appendix

- **FormID block (`Provenance.esp`):** `0x980` `Apo_Prov_Altmer_Ab`, `0x981` `ResonanceEffect` (player-only), `0x982` `Apo_Prov_Altmer_ResonancePerk`, `0x983` `VesselMagickaEffect` (`PeakValueMod Magicka +100`), `0x984` `MagicResistEffect` (`-25` / `-12.5` ResistMagic), `0x985–0x986` `ConvergenceSpell` (`6 s` carry-over marker, `SPIT 0x200000`), `0x987–0x988` `RefundSpell` (`+40` Magicka, `MagicSkill None`, `SPIT 0x200000`).
- **AVG counter:** `Apo_ResonanceStacks` aliased to `Variable05` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Entry points (`Apo_Prov_Altmer_ResonancePerk`):** `EP 29 ModSpellMagnitude` (Vessel `1.25 / 1.10 / 0.85`; Convergence `1.25`), `EP 30 ModSpellDuration` (Convergence `1.25`), `EP 36 ModIncomingDamage` (`1.2` / `1.1` below `25%` Magicka).
- **Runtime logic (`src/races/Altmer.cpp`):** `UpdateDualCastLatch` latches the dual-cast spell before Skyrim clears dual-cast state ahead of `TESSpellCastEvent`; `CONVERGENCE_HIT_LINGER = 0.15 s` keeps aimed AoE projectiles empowered across every struck target; `CONVERGENCE_PROJECTILE_TIMEOUT = 3.0 s`; reads optional `PoE_GLO_ALT_BloodRitualActive` for the FLICK status card while `Provenance - Paths of Empyrean.esp` splits Vessel bands on `PoE_GLO_ALT_BloodRitualActive == 0` (Magicka) vs. `1` (Health).
