# Orsimer — Oath-Forged

## In short

Pain does not break an Orsimer; it sets the iron. Orsimer wear Heavy Armour stronger and cheaper, stack Oath-Forged fury from every melee blow landed or taken, and feed on living foes with Bloodthirst until a wounded power attack tears back missing Health and hardens them against stagger.

## Base stats and growth

Orsimer boast the highest base Health (`135`), highest carry weight (`120` living, `135` vampire), heavy unarmed damage (`11`), and a `20 / 5 / 5` level-up spread built for juggernauts.

| Telemetry | Living (`OrcRace`) | Vampire (`OrcRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `135 / 60 / 115` (`310`) | `135 / 60 / 115` (`310`) |
| **Level-Up Spread (`Provenance.ini`)** | `+20 / +5 / +5` (`30`) | Inherits living (`+20 / +5 / +5`) |
| **Carry Weight** | `120` | `135` |
| **Regeneration (H / M / S)** | `0.50 / 0.85 / 3.80` | `0.23 / 1.28 / 4.37` |
| **Unarmed Damage / Reach** | `11` / `100` | `11` / `100` |
| **Height (Male / Female)** | `1.10` / `1.08` | `1.10` / `1.08` |
| **Major Skills (`+10`)** | Two-Handed, Smithing, Heavy Armour | Two-Handed, Smithing, Heavy Armour |
| **Minor Skills (`+5`)** | One-Handed, Block, Enchanting | One-Handed, Block, Enchanting |

## How it works

Heavy Armour yields `+10%` Armour Rating (physical shields spared) and wearing any piece of Heavy Armour cuts power attack Stamina costs by `15%`.

Every unblocked melee strike landed on a living target—and every unblocked melee blow you take—builds `1` **Oath-Forged** stack up to `10` stacks (`+3%` melee damage per stack, up to `+30%`, cooling out of combat after `3.0 s` at `1` stack every `1.5 s`). Landing a power attack while already holding `10` stacks triggers **Onryo Dread** (`-15%` attack damage to hostiles within `15 ft` for `4 s`).

Those stacks power **Bloodthirst**. Every unblocked melee blow against a living enemy returns Health in proportion to your current stacks: with **Precision** installed, the default `1.5%` slider scales by `6.67` into `10%` of actual hit damage at `10` stacks (`1%` per stack); without Precision, it restores `1.5%` of max Health per hit at `10` stacks (`0.15%` per stack). When battle drives you below `70%` Health, landing a power attack on a living foe spends all held stacks at once (**Bloodthirst Spend**): you immediately tear back `4%` of your missing Health per stack spent (up to `40%` missing Health at `10` stacks) and gain **Unbroken Pariah**, granting complete immunity to incoming stagger for `5 s`.

The bloodless yield nothing, so undead, daedra, dwarven machines, ghosts, familiars, vampires, gargoyles, ice wraiths, wisps, and magic anomalies cannot be drained—and power attacking them below `70%` Health preserves your stacks instead of wasting them.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Iron-Forged Heavy Posture** | Wearing Heavy Armour | `+10%` Heavy Armour Rating (shields spared) & `-15%` power attack Stamina cost. |
| **Oath-Forged** | Unblocked melee hit dealt or taken (`0.25 s` cleave gap) | Up to `10` stacks; `+3%` melee damage per stack (`+30%` max). |
| **Bloodthirst Trickle** | Unblocked melee hit vs. living (non-bloodless) foe | Returns Health scaling linearly with stacks (`~10%` hit damage at `10` stacks with Precision; `1.5%` max Health without Precision). Bypasses Orsimer's healing drawback. |
| **Bloodthirst Spend & Unbroken Pariah** | Power attack while `<70%` Health with `>=1` stack vs. living foe | Spends stacks to `0`; restores up to `40%` of missing Health (`4%` per stack) & grants `5 s` stagger immunity. |
| **Onryo Dread** | Power attack while already at `10` stacks | Hostiles within `15 ft` suffer `-15%` attack damage for `4 s`. |

## Drawbacks and mastery exits

Hardened Orsimer flesh resists gentle magic: incoming Restoration healing spells and scrolls (self-cast or ally-cast; potions and Bloodthirst are spared) are `50%` weaker, and non-combat magic (Restoration, Alteration, Illusion) costs `15%` more Magicka until Restoration mastery tempers your blood.

| Drawback | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|
| **Incoming healing spells & scrolls (`-50%`, potions & Bloodthirst spared) and Restoration / Alteration / Illusion spell cost (`+15%`).** | Halved (`-25%` healing, `+7.5%` cost): **Restoration 50** or **Respite** (Resto 40).<br>Overcome: **Restoration 75**. | Halved: **Restoration 50**, **Respite** (Resto 40), or **Paladin** (Resto 35).<br>Overcome: **Restoration 75** or **Urgency** (Resto 70). |

## Configuration

| Key (`Provenance.ini` `[Settings]`) | Default | Range | Effect |
|---|---:|---|---|
| `Bloodthirst` | `1.5` | `0.0–5.0` | Health returned per hit at `10` stacks (`%` of max Health without Precision; multiplied by `6.67` into `%` of hit damage with Precision). `0` turns trickle off; Spend still works. |

## Appendix

- **FormID block (`Provenance.esp`):** `0xC00` `Apo_Prov_Orsimer_Ab`, `0xC01` `OathForgedEffect` (player-only), `0xC02` `Apo_Prov_Orsimer_OathForgedPerk`, `0xC03–0xC04` `BloodthirstHealSpell` (magnitude overridden at cast; `MagicSkill None` so healing drawback never cuts it; `SPIT 0x200000`), `0xC05–0xC06` `PariahSpell` (`5 s`, `SPIT 0x200000`), `0xC07` `Apo_Prov_Orsimer_BloodlessList` (`16` keywords/races), `0xC08` `Apo_Prov_Orsimer_BloodthirstGoreSound` (`4` `.wav` files layered via `SKSE\CoreImpactFramework\Provenance\HM_Bloodthirst.json`).
- **AVG counter:** `Apo_OathForgedStacks` aliased to `Variable01` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Entry points (`Apo_Prov_Orsimer_OathForgedPerk`):** `EP 85 ModArmorRating` (`1.1` Heavy Armour, `ArmorShield == 0`), `EP 27 ModPowerAttackStamina` (`0.85`, `WornHasKeyword ArmorHeavy`), `EP 33 ModIncomingStagger` (`0.0` while `PariahEffect` active), `EP 35 ModAttackDamage` (`1.03..1.30` melee only), `EP 41 ModIncomingSpellMagnitude` (`0.50` / `0.75` Restoration `MagicRestoreHealth` Spell/Scroll), `EP 38 ModSpellCost` (`1.15` / `1.075` Restoration/Alteration/Illusion).
- **Precision integration (`src/races/Orsimer.cpp`):** requests `IVPrecision1`, hooks `AddPreHitCallback` (captures alive state before lethal blow so killing hits still count) and `AddPostHitCallback` (`a_hitData.totalDamage`, `BLOODTHIRST_DAMAGE_SCALE = 6.67f`). Bloodthirst trickle writes directly to `ACTOR_VALUE_MODIFIERS::kDamage` on `kHealth` for zero per-hit spell overhead.
