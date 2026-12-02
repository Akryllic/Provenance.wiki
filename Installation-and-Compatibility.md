# Installation and Compatibility

## In short

Provenance ships as a light plugin (`Provenance.esp`), a single SKSE DLL supporting Skyrim SE/AE `1.5.97`, `1.6.1170`, and `1.7.104`, an INI file, an Actor Value Generator configuration, and an optional ESL patch for Paths of Empyrean. Start a new game when installing; do not add or upgrade mid-playthrough.

## Requirements

Provenance relies on four hard dependencies so racial stacking counters, editor-ID lookups, and cross-runtime hooks run natively without Papyrus polling:

| Requirement | Role |
|---|---|
| **SKSE64** | Loads `Provenance.dll` and provides game events and task dispatch. |
| **Address Library for SKSE Plugins** | Resolves engine addresses across Skyrim `1.5.97`, `1.6.1170`, and `1.7.104`. |
| **powerofthree's Tweaks** | Enables runtime lookup of forms by Editor ID (required for FLICK drawback cards, INI-listed Green Pact forms, and optional mod interop). |
| **Actor Value Generator (AVG)** | Provides per-actor adaptive extra values for the nine racial stack counters defined in `Provenance_AVG.toml`. Without AVG, stack counters stay inert. |

Optional integrations are detected automatically at startup—nothing breaks if they are absent:

| Optional Mod | Integration Behaviour |
|---|---|
| **FLICK** | Adds the four-tab `F7` settings menu (`My Bloodline`, `Gameplay & Balance`, `Level-Up Attributes`, `Diagnostics`) and the draggable Racial Counter HUD widget. Without FLICK, every feature still works through `Provenance.ini`. |
| **Paths of Empyrean** | Install the optional `Provenance - Paths of Empyrean.esp` ESL patch to tie drawback mastery exits into PoE's perk tree, Altmer Blood Mage Health fullness, and PoE's armour and damage keywords. |
| **Precision** | Drives Orsimer Bloodthirst trickle off actual hit damage (`~10%` of hit damage at 10 stacks with the default `1.5%` slider) instead of max Health (`1.5%` of max Health at 10 stacks). |
| **TK Dodge RE + TK Dodge Addon** | Emits `TKDR_DodgeStart` animation events for Khajiit Lunar Rhythm and Redguard Shehai combat dodges, and provides `DodgeCostModifier` for Redguard's `25%` stance dodge discount. |
| **Core Impact Framework** | Layers Orsimer Bloodthirst gore impact audio (`HM_Bloodthirst.json`) onto living melee hits without replacing other hit-sound mods. |
| **Woodcutting Tweaks** | Green Pact automatically reads `ANDR_ChoppableTreeList` when `[GreenPact] bUseChoppableTreeList = 1`. |
| **Calibre - Critical Overhaul** | Reads Perk Entry Point `Calculate My Critical Hit Chance` directly, so Khajiit Lunar Rhythm and Redguard Gambit/Shehai crit bonuses feed Calibre's rolls cleanly. |
| **Spell Absorption Rework** | Detected automatically by Breton Direnni Riposte so hostile spell absorption markers still roll against the player's `AbsorbChance` for stack gains. |

## Installation and load order

Install with your mod manager (MO2 or Vortex) and enable `Provenance.esp`. Because `Provenance.esp` sets `Player` (`00000007`) starting attribute offsets to `0`, removes vanilla `Flames` and `Healing` from the player record, sets `iAVDSkillStart` and `fLegendarySkillResetValue` to `0`, and rewrites all twenty playable living and vampire `RACE` records, a **new game is required**.

Keep the plugin order clean so downstream patches do not wipe racial stats or abilities:

1. Load `Provenance.esp` below general vanilla bugfix packs and above your final conflict-resolution patch.
2. If you run **Paths of Empyrean**, load `Provenance - Paths of Empyrean.esp` below both `PathsOfEmpyrean.esp` and `Provenance.esp`.
3. If you run **High Poly Head**, racial morph overhauls, or **Synthesis** facegen patchers, forward Provenance's `RACE` `DATA` (base attributes, carry weight, regeneration, heights, unarmed stats, skills), `SPLO` abilities, and Bosmer's `GreenPact` keyword into your winning override, or re-run Synthesis after installing Provenance.

## Compatibility

Any other full race overhaul—including Aetherius, Imperious, Mannaz, Morningstar, or SimonRim/EnaiRim racial modules—is incompatible because both mods replace the same twenty playable `RACE` records and racial abilities. Mods that edit `NPC_ Player` (`00000007`), `GMST iAVDSkillStart`, `GMST fLegendarySkillResetValue`, `PERK wardAbsorb` (`00068BCC`), or the ten `RacialPowers*` loading screens (`LSCR`) need a simple xEdit conflict-resolution patch so Provenance's changes stay intact.

Custom playable races work without a patch for level-up attribute spreads: any race not listed in `Provenance.ini` uses `[Default]` (`+10 / +10 / +10`), and adding a `[CustomRaceEditorID]` section exposes it on the FLICK `Level-Up Attributes` page on the next load. Custom races do not receive one of the ten vanilla bloodline abilities unless a patch grants them the corresponding `Apo_Prov_*_Ab` spell.

## Appendix

| Plugin | ESL | Masters |
|---|---|---|
| `Provenance.esp` | Yes (`0x200`) | `Skyrim.esm`, `Dawnguard.esm`, `HearthFires.esm`, `Dragonborn.esm` |
| `Provenance - Paths of Empyrean.esp` | Yes (`0x200`) | `Skyrim.esm`, `Update.esm`, `Dragonborn.esm`, `LostGrimoire.esp`, `PathsOfEmpyrean.esp`, `Provenance.esp` |

Shipped runtime files under `Data\`:

- `Data\SKSE\Plugins\Provenance.dll`
- `Data\SKSE\Plugins\Provenance.ini`
- `Data\SKSE\Plugins\ActorValueData\Provenance_AVG.toml`
- `Data\SKSE\CoreImpactFramework\Provenance\HM_Bloodthirst.json`
- `Data\Interface\Provenance\arcane_atlas.png`
- `Data\Sound\FX\provenance\bloodthirst\bloodthirst_01.wav` through `bloodthirst_04.wav`
