# Nord — Sovngarde's Mettle

## In short

Nords fight cold until blood warms them. Power attacks, bashes, and Shouts build Sovngarde's Mettle, their Shouts hit harder and recover faster on kills, and a brush with death triggers a once-per-battle Stamina and Two-Handed surge.

## Base stats and growth

Nords bring high Health and Stamina (`120` each), tall reach, and a `15 / 5 / 10` level-up spread favoring front-line melee builds.

| Telemetry | Living (`NordRace`) | Vampire (`NordRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `120 / 80 / 120` (`320`) | `120 / 80 / 120` (`320`) |
| **Level-Up Spread (`Provenance.ini`)** | `+15 / +5 / +10` (`30`) | Inherits living (`+15 / +5 / +10`) |
| **Carry Weight** | `110` | `125` |
| **Regeneration (H / M / S)** | `0.60 / 0.90 / 3.10` | `0.27 / 1.35 / 3.57` |
| **Unarmed Damage / Reach** | `7` / `99` | `7` / `99` |
| **Height (Male / Female)** | `1.08` / `1.06` | `1.08` / `1.06` |
| **Major Skills (`+10`)** | Heavy Armour, Two-Handed, Block | Heavy Armour, Two-Handed, Block |
| **Minor Skills (`+5`)** | Smithing, Lockpicking, Archery | Smithing, Lockpicking, Archery |

## How it works

Nord blood carries `35%` Frost Resistance, deals `15%` more weapon damage to Mer (Altmer, Dunmer, Bosmer, Orsimer, and their vampire variants), and increases hostile Shout magnitude and duration by `15%`.

Landing a power attack, landing a bash (even if blocked), or firing a Shout builds **Sovngarde's Mettle** up to `5` stacks (`+4%` melee attack damage and `+4%` melee target stagger per stack, up to `+20%` each). Reaching `3` stacks warms your blood mid-fight, shaking off both Health-threshold drawbacks; landing a power attack while already holding `5` stacks triggers **Onryo Dread**, cutting nearby enemies' attack damage within `15 ft` by `15%` for `4 s`. Out of combat, Mettle waits `3.0 s` before cooling by `1` stack every `1.5 s`.

Slaying an enemy while your Voice is recovering triggers **Thu'um Rekindled**: once per Shout cooldown, your remaining recovery drops by `33%` (configurable up to `50%`), and melee power attacks deal `25%` more damage for `15 s` (or `+20%` to all melee blows if `ThuumMelee = 1`). Once per fight (re-arming after `30 s` out of combat), dropping below `30%` Health fires **Nord Crisis**, restoring `250` Stamina immediately and boosting Two-Handed (Battleaxe, Greatsword, Warhammer) power attack damage by `50%` for `15 s`.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Innate Resistance & Foe Bonus** | Always active | `35%` Frost Resistance; `+15%` attack damage vs. Mer; `+15%` magnitude & duration on `24` hostile Shouts. |
| **Sovngarde's Mettle** | Power attack, bash, or Shout | Up to `5` stacks; `+4%` melee damage & stagger per stack (`+20%` max). At `3` stacks, lifts opening drawbacks. |
| **Onryo Dread** | Power attack while already at `5` Mettle stacks | Hostiles within `15 ft` suffer `-15%` attack damage for `4 s`. |
| **Thu'um Rekindled** | Kill while Voice is recovering | Cuts `33%` off remaining Shout recovery (once per Shout) & adds `+25%` melee power attack damage for `15 s` (`ThuumPower = 1`). |
| **Nord Crisis** | Drop below `30%` Health in combat (once per fight) | Restores `250` Stamina & boosts Two-Handed power attack damage by `+50%` for `15 s`. |

## Drawbacks and mastery exits

Until battle warms your blood—or armour and Thu'um training temper it—Nords open vulnerable at high Health and resist magic poorly.

| Drawback | Early / Peak Bypass | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|---|
| **Opening damage taken:** `+20%` physical damage taken while at `>=85%` Health. | Shaken off at `3` Mettle stacks. | Overcome at **Heavy Armour 20** or **Light Armour 25**. | Overcome with **Bulwark** (HA 20) or **Battle Rush** (LA 25). |
| **Health regen pause:** Passive Health regeneration pauses at `>=70%` Health. | Lifted **in combat** at `3` Mettle stacks. | Overcome with **Conditioning** (HA 70) or **Matching Set** (LA 70). | Overcome with **Conditioning** (HA 70) or **Light Matching Set II** (LA 70). |
| **Magic vulnerability:** `-15%` Magic Resistance. | None. | Overcome at **Heavy Armour 35**, **Light Armour 50**, or **Speech 30**. | Overcome with **Reflective Carapace** (HA 35), **Elusive Zephyr** (LA 50), or **Dovahziil** (Speech 30). |

## Configuration

| Key (`Provenance.ini` `[Settings]`) | Default | Range | Effect |
|---|---:|---|---|
| `ThuumCooldown` | `33` | `0–50` | `%` of remaining Shout cooldown cut on kill (`0` disables Thu'um Rekindled). |
| `ThuumMelee` | `0` | `0` / `1` | Applies `+20%` melee damage (all melee swings) during Thu'um Rekindled. |
| `ThuumPower` | `1` | `0` / `1` | Applies `+25%` melee power attack damage during Thu'um Rekindled. |

## Appendix

- **FormID block (`Provenance.esp`):** `0x880` `Apo_Prov_Nord_Ab`, `0x881` `MettleEffect` (player-only), `0x882` `Apo_Prov_Nord_MettlePerk`, `0x883` `MagicResistEffect` (`-15` ResistMagic), `0x884` `RegenPauseEffect` (`-1000` HealRateMult), `0x885–0x887` `CrisisSpell`/`CrisisStaminaEffect`/`CrisisPowerEffect`, `0x888–0x88A` `ThuumRekindledSpell`/`Effect`/`Perk`, `0x88B` `Apo_Prov_Nord_HostileShoutsList` (`24` hostile shout spells), `0x88C–0x88D` `ThuumMeleeSetting`/`ThuumPowerSetting`. Also overrides vanilla `RaceNord` (`000AA020`) to `35%` Frost Resistance.
- **AVG counter:** `Apo_SovngardeMettleStacks` aliased to `Variable03` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Entry points:** `Apo_Prov_Nord_MettlePerk` uses `EP 35 ModAttackDamage` (Mer `1.15`, Mettle `1.04..1.20` non-bow/staff), `EP 34 ModTargetStagger` (`1.04..1.20` excluding equipped bow/crossbow `7`/`12`), `EP 31 ModPowerAttackDamage` (`1.5` Crisis on `WeapTypeBattleaxe`/`Greatsword`/`Warhammer`), `EP 29/30 ModSpellMagnitude/Duration` (`1.15` on `MagicShout` + `0x88B`), and `EP 36 ModIncomingDamage` (`1.2` at `Health >= 0.85` & `Mettle < 3`). `Apo_Prov_Nord_ThuumRekindledPerk` uses `EP 31` (`1.25`, `ThuumPower == 1`) and `EP 35` (`1.20`, `ThuumMelee == 1`).
- **Runtime logic (`src/races/Nord.cpp`):** `WatchShouts` monitors `HighProcessData::voiceRecoveryTime` rises to count shouts; `METTLE_SWING_GAP = 0.25 s`; `NORD_CRISIS_HEALTH = 0.30`; `FIGHT_REARM_DELAY = 30.0 s`.
