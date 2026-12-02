# Dunmer — Veloth's Flame

## In short

Ash clings to a Dunmer blade. Holding a sword or dagger in your right hand strengthens Fire and Illusion magic, weaving strikes and casts into Ash-Brand while near-death wakes the escalating flames of Veloth's Pyre.

## Base stats and growth

Dunmer carry an even `105 / 105 / 105` starting spread (`315` total) and a `10 / 10 / 10` level-up curve built for agile blade-and-spell hybrids.

| Telemetry | Living (`DarkElfRace`) | Vampire (`DarkElfRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `105 / 105 / 105` (`315`) | `105 / 105 / 105` (`315`) |
| **Level-Up Spread (`Provenance.ini`)** | `+10 / +10 / +10` (`30`) | Inherits living (`+10 / +10 / +10`) |
| **Carry Weight** | `100` | `115` |
| **Regeneration (H / M / S)** | `0.45 / 1.85 / 2.65` | `0.20 / 2.78 / 3.05` |
| **Unarmed Damage / Reach** | `5` / `96` | `5` / `96` |
| **Height (Male / Female)** | `1.03` / `1.015` | `1.03` / `1.015` |
| **Major Skills (`+10`)** | Destruction, Light Armour, One-Handed | Destruction, Light Armour, One-Handed |
| **Minor Skills (`+5`)** | Sneak, Illusion, Alchemy | Sneak, Illusion, Alchemy |

## How it works

Dunmer blood grants `35%` Fire Resistance. Whenever your right hand holds a **One-Handed Sword** or **One-Handed Dagger**, your Destruction Fire spells and Illusion spells deal `25%` more magnitude and cost `15%` less Magicka.

Landing right-hand sword or dagger hits builds **Cinder-Edge** up to `3` stacks (`+5%` Fire and Illusion spell magnitude per stack, up to `+15%`). Casting any Fire or Illusion spell, scroll, or staff consumes all Cinder-Edge stacks—empowering that cast even for flying projectiles—and ignites your right-hand blade with **Ash-Brand** for `5 s`. While Ash-Brand burns, right-hand blade strikes deal `+5 / +10 / +15` instant Fire damage and strip `5% / 10% / 15%` Fire and Magic Resistance for `5 s` (scaling with the `1 / 2 / 3` stacks spent).

Once per fight (re-arming after `30 s` out of combat), dropping below `20%` Health (`PyreHealth`, configurable) wakes **Veloth's Pyre** for `20 s`: you gain `+40%` Fire Resistance and a hostile fire cloak burning nearby foes for `15` Fire damage per second. Every kill while the Pyre burns triggers **Onryo Dread** (`-15%` attack damage to hostiles within `15 ft` for `4 s`), refreshes the `20 s` timer, and stokes the cloak hotter—`27.5` Fire/s at Tier 2 and `40` Fire/s at Tier 3.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Right-Hand Blade Posture** | Right hand = 1H Sword or Dagger | Fire and Illusion spells gain `+25%` magnitude and `-15%` cost. |
| **Cinder-Edge** | Right-hand sword or dagger hit | Up to `3` stacks; `+5%` Fire and Illusion spell power per stack (`+15%` max). |
| **Ash-Brand** | Cast Fire or Illusion while holding `1–3` Cinder-Edge stacks | Spends stacks; for `5 s`, right-hand blade hits sear targets for `+5/+10/+15` Fire damage and `-5%/-10%/-15%` Fire & Magic Resistance (`5 s`). |
| **Veloth's Pyre** | Drop below `20%` Health in combat (once per fight) | `20 s` of `+40%` Fire Resistance and `15 -> 27.5 -> 40` Fire/s cloak; kills refresh duration, raise tier, and fire **Onryo Dread**. |

## Drawbacks and mastery exits

Affinity for flame dulls Frost and Shock Destruction magic by `30%` and drops Frost Resistance by `15%` until multi-elemental Destruction is mastered.

| Drawback | Standalone (`Provenance.esp`) | Paths of Empyrean (`Provenance - Paths of Empyrean.esp`) |
|---|---|---|
| **Frost & Shock power (`-30%`) and Frost Resistance (`-15%`).** | Halved (`-15%` power, `-7.5%` Frost Resist): **Augmented Frost II** or **Augmented Shock II** (Destr 60).<br>Overcome: **Destruction 60**. | Halved: **Elementalist** (Destr 45) or **Augmented Frost / Shock II** (Destr 55).<br>Overcome: **Force of Nature** (Destr 60). |

## Configuration

| Key (`Provenance.ini` `[Settings]`) | Default | Range | Effect |
|---|---:|---|---|
| `PyreHealth` | `20` | `0–30` | Health `%` at or below which Veloth's Pyre triggers (`0` disables Pyre). |

## Appendix

- **FormID block (`Provenance.esp`):** `0xA00` `Apo_Prov_Dunmer_Ab`, `0xA01` `FlameEffect` (player-only), `0xA02` `Apo_Prov_Dunmer_FlamePerk`, `0xA03` `FrostWeaknessEffect` (`-15` / `-7.5` ResistFrost), `0xA04–0xA05` `AshBrandBuffSpell` (`5 s`), `0xA06–0xA0B` `AshBrandHitSpell1–3` & hit effects (`5/10/15` Fire + `-5/-10/-15` Fire/Magic Resist `5 s`), `0xA0C–0xA16` `PyreSpell1–3` (`20 s`, `+40` Fire Resist + `15 / 27.5 / 40` Fire/s cloak), `0xA17–0xA1C` `CinderCarrySpell1–3` (`3 s` aimed-projectile carry-over). Overrides `RaceDarkElf` (`000AA021`) to `35%` Fire Resistance.
- **AVG counter:** `Apo_CinderEdgeStacks` aliased to `Variable06` in `Provenance.esp` and `Provenance - Paths of Empyrean.esp`.
- **Runtime logic (`src/races/Dunmer.cpp`):** `IsRightHandBlade` checks `attackData->IsLeftAttack()` so dual-wielding identical swords ignores left-hand swings; `TryAshBrandHit` dispels lower/other `AshBrandHitSpell` tiers before casting so resistance debuffs never stack across tiers; `CARRY_HIT_LINGER = 0.15 s` keeps aimed AoE Fire spells empowered across every struck target.
