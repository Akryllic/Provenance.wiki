# Bosmer — Green Pact

## In short

Patient aim strips the quarry before steel closes in. Bosmer stack bow cadence and brand targets with Mark of the Horn to strip armour and speed, then either sustain Stamina at full cadence with Pact Shot or close in for Hunter's Pounce.

## Base stats and growth

Bosmer combine `120` Stamina, fast Stamina regeneration (`4.20` living, `4.83` vampire), compact height, and a `10 / 5 / 15` level-up spread geared toward mobile marksmen and skirmishers.

| Telemetry | Living (`WoodElfRace`) | Vampire (`WoodElfRaceVampire`) |
|---|---:|---:|
| **Base Health / Magicka / Stamina** | `100 / 100 / 120` (`320`) | `100 / 100 / 120` (`320`) |
| **Level-Up Spread (`Provenance.ini`)** | `+10 / +5 / +15` (`30`) | Inherits living (`+10 / +5 / +15`) |
| **Carry Weight** | `90` | `105` |
| **Regeneration (H / M / S)** | `0.35 / 1.00 / 4.20` | `0.16 / 1.50 / 4.83` |
| **Unarmed Damage / Reach** | `4` / `88` | `4` / `88` |
| **Height (Male / Female)** | `0.92` / `0.94` | `0.92` / `0.94` |
| **Major Skills (`+10`)** | Archery, Sneak, Alchemy | Archery, Sneak, Alchemy |
| **Minor Skills (`+5`)** | Light Armour, Pickpocket, Lockpicking | Light Armour, Pickpocket, Lockpicking |

## How it works

Bosmer blood starts with `35%` Poison Resistance and `35%` Disease Resistance. Every arrow or bolt hit (`WeapTypeBow`) builds `1` **Green Pact** stack up to `6` stacks (`+5%` bow/crossbow damage per stack, up to `+30%`) and brands the struck target with **Mark of the Horn** for `6 s` (`-75` Armour Rating and `-15%` movement speed). Out of combat, stacks wait `3.0 s` before cooling by `1` every `1.5 s`.

Holding full `6 / 6` stacks unlocks **Pact Shot**: shooting an already-marked target refreshes Mark of the Horn and restores `10` Stamina immediately.

When the quarry closes distance—or you close in to finish it—**Hunter's Pounce** rewards disciplined aim: melee strikes against a Marked target while holding at least `1` Green Pact stack deal `+15%` melee damage and spend only `1` stack per swing instead of losing the full bar. By contrast, landing a melee hit on an **unmarked** target immediately wipes all held Green Pact stacks to `0`.

| Mechanic | Trigger | Effect |
|---|---|---|
| **Innate Resistance** | Always active | `35%` Poison Resistance & `35%` Disease Resistance. |
| **Green Pact Cadence & Mark of the Horn** | Bow or crossbow hit on a living target | Builds `1` stack (max `6`, `+5%` ranged damage each, `+30%` max) and brands target for `6 s` (`-75` AR, `-15%` movement speed). |
| **Pact Shot** | Bow hit on an already-marked target at `6 / 6` stacks | Refreshes Mark of the Horn and restores `10` Stamina. |
| **Hunter's Pounce** | Melee strike on a Marked target while holding `>=1` stack | `+15%` melee damage, spending `1` stack per strike (even on the final `1 -> 0` strike). Hitting an unmarked target in melee wipes stacks to `0`. |

## Drawbacks and mastery exits

Straying off the hunt dulls close steel: against **unmarked** foes within arm's reach (`<=250` game units, roughly `12 ft`), non-Two-Handed melee strikes deal `15%` less damage and Two-Handed strikes (`Greatsword`, `Battleaxe`, `Warhammer`) deal `20%` less damage. Branding a target with Mark of the Horn bypasses this penalty immediately.

Bosmer are also bound by the **Green Pact**, forbidding plant harvesting, woodcutting, and plant-based foods. See the dedicated [Green Pact Guide](Green-Pact-Guide.md) for the full forbidden lists, crosshair refusal hook, follower rules, and INI options.

| Drawback | Early / Peak Bypass | Standalone & Paths of Empyrean |
|---|---|---|
| **Unmarked close-range melee:** `-15%` (non-2H melee) / `-20%` (Two-Handed) within `250` units. | Bypassed against any target branded with **Mark of the Horn**. | Halved (`-7.5%` / `-10%`): **One-Handed 50** or **Two-Handed 50**.<br>Overcome: **One-Handed 75** or **Two-Handed 75**. (Pure skill gates; no PoE override needed.) |
| **Green Pact:** forbids plant harvesting, woodcutting, and plant foods (`90 min` **Green Pact Broken** zeros food benefits). | Configurable via `GreenPactMode` (`0` Block, `1` Allow with Penalty, `2` Off). | See [Green Pact Guide](Green-Pact-Guide.md). |

## Configuration

| Key (`Provenance.ini`) | Default | What It Controls |
|---|---|---|
| `[Settings] GreenPactMode` | `0` | `0` Block Harvesting, `1` Allow with Penalty Spell, `2` Off (also lifts food penalty). |
| `[GreenPact] bUseChoppableTreeList` | `1` | Include Woodcutting Tweaks' `ANDR_ChoppableTreeList`. |
| `[GreenPact] bCastPenaltySpell` | `1` | Cast `90 min` **Green Pact Broken** on refused harvests in Mode `0`. |
| `[GreenPact] fNotifyCooldown` | `4.0` | Minimum seconds between refusal notifications. |
| `[GreenPact] ExtraForbiddenForms` | `WoodChoppingBlock, WoodChoppingBlockSnow, DLC2WoodChoppingBlockAsh, ResourceObjectSawmill` | Extra forbidden base Editor IDs. |

## Appendix

- **FormID block (`Provenance.esp`):** `0xD00` `Apo_Prov_Bosmer_Ab`, `0xD01` `GreenPactEffect` (player-only), `0xD02` `Apo_Prov_Bosmer_GreenPactPerk`, `0xD03–0xD05` `MarkSpell`/`MarkArmorEffect` (`-75` DR)/`MarkSlowEffect` (`-15` SpeedMult, `6 s`, `SPIT 0x200000`), `0xD06–0xD07` `PactStaminaSpell` (`+10` Stamina, `SPIT 0x200000`), `0xD08–0xD0A` `OathPenaltySpell/Effect/Perk` (`5400 s`), `0xD0B` `OathBrokenMsg`, `0xD0C` `GreenPact` `KYWD`, `0xD0D–0xD10` forbidden `FLST`s (`32` plants, `51` trees, `45` produce items, `25` veggie foods). Overrides `RaceWoodElf` (`000AA025`) to `35%` Poison & `35%` Disease Resistance.
- **AVG counter:** `Apo_GreenPactStacks` aliased to `Variable02` in `Provenance.esp`.
- **Runtime logic (`src/races/Bosmer.cpp`, `src/GreenPact.cpp`):** `DeferPounceSpend` defers the `1`-stack Hunter's Pounce decrement via `SKSE::GetTaskInterface()->AddTask` so `EP 35` still sees the final stack on enchanted or Precision hits.
