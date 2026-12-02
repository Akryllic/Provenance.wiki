# Imperial — Legion Discipline

## In short

Hold the line; break the counter. Imperials are disciplined frontline fighters who open strong at high Health, build momentum through blocks, bashes, and counter-strikes, and rally nearby allies with Commanding Riposte.

## Base stats and growth

Imperials open with the highest base attribute total (`325`) alongside a balanced `10 / 10 / 10` level-up spread. Vampire variants share living attributes, physical profile, skills, and abilities while gaining `+15` carry weight and shifted regeneration rates.

| Telemetry | Living (`ImperialRace`) | Vampire (`ImperialRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `110 / 105 / 110` (`325`) | `110 / 105 / 110` (`325`) |
| **Level-Up Spread (`Provenance.ini`)** | `+10 / +10 / +10` (`30`) | Inherits living (`+10 / +10 / +10`) |
| **Carry Weight** | `100` | `115` |
| **Regeneration (H / M / S)** | `0.58 / 1.50 / 2.70` | `0.26 / 2.25 / 3.11` |
| **Unarmed Damage / Reach** | `6` / `96` | `6` / `96` |
| **Height (Male / Female)** | `1.015` / `0.985` | `1.015` / `0.985` |
| **Major Skills (`+10`)** | One-Handed, Block, Heavy Armour | One-Handed, Block, Heavy Armour |
| **Minor Skills (`+5`)** | Speech, Restoration, Archery | Speech, Restoration, Archery |

## How it works

While standing at or above `70%` Health, your Swords, Greatswords, Spears, and Crossbows deal `15%` more damage, and raising a block reflects `10%` of incoming melee damage back onto attackers.

Defensive play feeds **Legion Discipline** up to `5` stacks, adding `+4%` Block effectiveness and `+4%` weapon damage per stack (`+20%` each at max stacks, excluding unarmed and staves). Blocking an incoming attack builds `1` stack and opens a `2.5 s` counter-strike window; landing a bash or a weapon hit inside that window builds another stack. Striking or bashing an enemy who is mid power attack or mid spell cast triggers **Wind-up Counter**, awarding `2` stacks at once. Out of combat, stacks wait `3.0 s` before cooling by `1` every `1.5 s`.

At `5` stacks, your next bash or melee power attack spends the stack on **Commanding Riposte**: you immediately recover `50` Stamina, shatter the struck target's guard (`-100` Armour Rating for `6 s`), and rally every friendly combatant, teammate, or allied summon within `30 ft` (`+15%` attack damage and `+50` Armour Rating for `10 s`).

| Mechanic | Trigger | Effect |
|---|---|---|
| **Legion Posture** | `>=70%` Health | `+15%` damage with Swords, Greatswords, Spears, and Crossbows. |
| **Shield-Wall Reflect** | While blocking | Reflects `10%` of incoming melee damage. |
| **Legion Discipline** | Block, bash, or strike within `2.5 s` of a block (`+2` vs. enemy power attack or spell cast) | Up to `5` stacks; `+4%` Block effectiveness and `+4%` weapon damage per stack. |
| **Commanding Riposte** | Bash or melee power attack at `5` stacks | Spends `5 -> 0`; restores `50` Stamina, target `-100` AR (`6 s`), allies within `30 ft` gain `+15%` attack damage & `+50` AR (`10 s`). |

## Drawbacks and mastery exits

Strict legion rationing dulls potions taken while healthy, and formation drill works against ambush tactics and unmechanized bows until trained out.

| Drawback | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|
| **Potion rationing:** Health & Stamina potions are `40%` weaker when drunk at `>=50%` Health or Stamina (food excluded; dual Health+Stamina potions never double-penalize). | Overcome at **Alchemy 20**. | Overcome with **White Witchery** (Alchemy 20) or **Long-Lasting** (Alchemy 45). |
| **Covert penalty:** Sneak attacks deal `25%` less damage. | Overcome at **Sneak 50**. | Overcome at **Sneak 50**. |
| **Bow draw penalty:** Unmechanized bows (not crossbows) draw `20%` slower. | Overcome at **Archery 50** or **Quick Shot** (Archery 70). | Overcome at **Archery 50** or **Quick Shot** (Archery 25). |

## Configuration

Imperial uses the shared `[Settings]` toggles (`RacialDrawbacks`, `DrawbackMastery`) and `[ImperialRace]` level-up spread (`Health = 10`, `Magicka = 10`, `Stamina = 10`) in `Data/SKSE/Plugins/Provenance.ini`. See [INI and AVG Reference](INI-and-AVG-Reference.md).

## Appendix

- **FormID block (`Provenance.esp`):** `0xA80` `Apo_Prov_Imperial_Ab`, `0xA81` `Apo_Prov_Imperial_LegionEffect` (player-only `GetIsReference 0x14`), `0xA82` `Apo_Prov_Imperial_LegionPerk`, `0xA83` `ReflectEffect` (`PeakValueMod ReflectDamage 10`, `IsBlocking == 1`), `0xA84` `BowDrawEffect` (`PeakValueMod WeaponSpeedMult -0.2`, `GetEquippedItemType Right == 7`), `0xA85–0xA8B` Commanding Riposte Self/Shatter/Rally spells & effects (all `SPIT 0x200000`).
- **AVG counter:** `Apo_LegionDisciplineStacks` aliased to `Variable07` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Entry points (`Apo_Prov_Imperial_LegionPerk`):** `EP 35 ModAttackDamage` (`1.15` Posture on `WeapTypeSword`/`WeapTypeGreatsword` and `Right == 12` + `WeapTypeBow`; `1.04..1.20` stack tiers), `EP 21 ModPercentBlocked` (`1.04..1.20`), `EP 41 ModIncomingSpellMagnitude` (`0.60` split across 3 mutually exclusive Health/Stamina bands), `EP 18 ModSneakAttackMult` (`0.75`).
- **Runtime logic (`src/races/Imperial.cpp`):** `COUNTER_WINDOW = 2.5 s`, `LEGION_SWING_GAP = 0.25 s`, `LEGION_BLOCK_GAP = 0.25 s`, `RALLY_RADIUS = 640.0` units (`30 ft`), `RALLY_DURATION = 10.0 s`. `g_reachedMaxAt` prevents the swing that reaches `5` stacks from immediately spending itself on a cleave.
