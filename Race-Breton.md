# Breton — Direnni Riposte

## In short

Turn an enemy's spell back across the seal. Bretons specialize in counter-magic—absorbing and blocking hostile spells to charge Direnni Riposte before silencing and draining casters with Lion's Counter-Seal.

## Base stats and growth

Bretons start with high Magicka (`120`), strong Magicka regeneration (`2.35`), and a `5 / 15 / 10` level-up spread suited to spellswords and ward-wielding mages.

| Telemetry | Living (`BretonRace`) | Vampire (`BretonRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `95 / 120 / 95` (`310`) | `95 / 120 / 95` (`310`) |
| **Level-Up Spread (`Provenance.ini`)** | `+5 / +15 / +10` (`30`) | Inherits living (`+5 / +15 / +10`) |
| **Carry Weight** | `90` | `105` |
| **Regeneration (H / M / S)** | `0.40 / 2.35 / 2.00` | `0.18 / 3.53 / 2.30` |
| **Unarmed Damage / Reach** | `3` / `93` | `3` / `93` |
| **Height (Male / Female)** | `0.985` / `0.95` | `0.985` / `0.95` |
| **Major Skills (`+10`)** | Restoration, One-Handed, Conjuration | Restoration, One-Handed, Conjuration |
| **Minor Skills (`+5`)** | Speech, Alchemy, Destruction | Speech, Alchemy, Destruction |

## How it works

Breton blood starts with `15%` Magic Resistance, `10%` player-only Spell Absorption, `25%` cheaper Conjuration spells, and Restoration Wards that absorb `50%` of incoming spell Magicka—rising to `100%` once you take the **Ward Absorb** perk.

Hostile magic fuels **Direnni Riposte**: absorbing a hostile spell with a Ward, blocking a hostile spell or staff blast with a shield or weapon, or triggering innate Spell Absorption grants `1` stack (up to `3` stacks) and refreshes a `6 s` rolling timer (paused while game menus are open). Each stack boosts all five magic schools and Bound Weapon damage by `+8%` (`+24%` at `3` stacks).

At `3` stacks, your next weapon strike (non-staff, non-bash) or hostile offensive spell discharges **Lion's Counter-Seal**. The triggering attack keeps its full `+24%` boost while draining `40` Magicka from the target, interrupting any active cast, silencing the target for `2 s`, and restoring `25` Magicka and `25` Stamina to you.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Innate Ward & Arcane Craft** | Always active | `15%` Magic Resistance; `10%` Spell Absorption; `-25%` Conjuration cost; `50%` Ward Magicka Absorption (`100%` with **Ward Absorb**). |
| **Direnni Riposte** | Ward absorb, shield/weapon spell block, or innate Spell Absorption vs. hostile magic | Up to `3` stacks for `6 s` rolling; `+8%` spell magnitude (5 schools) and Bound Weapon damage per stack (`+24%` max). |
| **Lion's Counter-Seal** | Next weapon strike or hostile spell at `3` stacks | Spends `3 -> 0`; target loses `40` Magicka & is **Silenced** for `2 s`; restores `+25` Magicka & `+25` Stamina to you. |

## Drawbacks and mastery exits

Half-elven frames get less protection from worn physical armour (physical shields are spared) and lose weapon force when Magicka runs dry. Robes with Mage Armour avoid the armour penalty completely, and holding a Bound Weapon in either hand bypasses the low-Magicka weapon penalty.

| Drawback | Early / Peak Bypass | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|---|
| **Physical armour rating:** Light and Heavy Armour give `20%` less Armour Rating (shields spared). | Unarmoured robes (such as Mage Armour) avoid the penalty. | Halved (`-10%`): **Light Armour 50** or **Heavy Armour 50**.<br>Overcome: **Matching Set** (LA 70 or HA 70). | Halved (`-10%`): **Light Armour 50** or **Heavy Armour 50**.<br>Overcome: **Light Matching Set II** (LA 70) or **Heavy Matching Set II** (HA 70). |
| **Low-Magicka weapon damage:** Physical weapons deal `15%` less damage below `50%` Magicka (unarmed spared). | Bypassed immediately while holding any **Bound Weapon** in either hand. | Overcome at **One-Handed 60** or **Block 60**. | Overcome with **Weaving Dance** (1H 60) or **Conduit** (Block 60). |

## Configuration

Breton uses the shared `[Settings]` toggles (`RacialDrawbacks`, `DrawbackMastery`) and `[BretonRace]` level-up spread (`Health = 5`, `Magicka = 15`, `Stamina = 10`) in `Data/SKSE/Plugins/Provenance.ini`. See [INI and AVG Reference](INI-and-AVG-Reference.md).

## Appendix

- **FormID block (`Provenance.esp`):** `0xB80` `Apo_Prov_Breton_Ab`, `0xB81` `RiposteEffect` (player-only), `0xB82` `Apo_Prov_Breton_RipostePerk`, `0xB83` `SpellAbsorbEffect` (`10` AbsorbChance, player-only), `0xB84–0xB86` `CounterSealSelfSpell` (`+25` Magicka & `+25` Stamina, `SPIT 0x200000`), `0xB87–0xB89` `CounterSealTargetSpell` (`-40` Magicka drain Recover OFF + `2 s` Silence marker, `SPIT 0x200000`), `0xB8A–0xB8B` `CarrySpell` (`3 s` aimed-spell `+24%` carry-over). Overrides `RaceBreton` (`000AA01F`) to `15%` Magic Resistance and `wardAbsorb` (`00068BCC`) EP 0 priority `0 -> 1`.
- **AVG counter:** `Apo_DirenniRiposteStacks` aliased to `Variable09` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Entry points (`Apo_Prov_Breton_RipostePerk`):** `EP 38 ModSpellCost` (`0.75` Conjuration), `EP 71 ModWardMagickaAbsorptionPct` (`Set Value 0.5` without `wardAbsorb`, `Set Value 1.0` with `wardAbsorb`), `EP 29 ModSpellMagnitude` (`1.08..1.24` + carry-over `1.24`), `EP 35 ModAttackDamage` (`1.08..1.24` Bound Weapons; `0.85` drawback `<50%` Magicka excluding Bound Weapons & Unarmed), `EP 85 ModArmorRating` (`0.80` / `0.90` on `ArmorLight` or `ArmorHeavy` with `ArmorShield == 0`).
- **SKSE hooks (`src/races/Breton.cpp`):** `TESMagicWardHitEvent` sink (`WardState::kAbsorb` on hostile spells), `PlayerCharacter::VTABLE[4]` slot `0x0B` (`MagicTarget::CheckAbsorb`), `ActorMagicCaster::VTABLE[0]` slot `0x0A` (`CheckCast` blocking silenced actors across `kSpell`/`kPower`/`kVoicePower`/`kLesserPower`/`kScroll`/`kStaffEnchantment`), plus optional `SpellAbsorptionRework.esp` effect interop (`0x80A`, `0x80F`, `0x819`). `DeferCounterSeal` schedules stack clearance via `SKSE::GetTaskInterface()->AddTask` so 3-stack enchanted hits finish `ModAttackDamage` at `+24%`.
