# INI and AVG Reference

## In short

Provenance reads all gameplay, HUD, Green Pact, and level-up settings from `Data/SKSE/Plugins/Provenance.ini`, and stores its nine per-actor stack counters through `Data/SKSE/Plugins/ActorValueData/Provenance_AVG.toml`. Editing the INI by hand works with or without FLICK; editing in FLICK rewrites only the changed line in place, preserving comments and section order.

## Provenance.ini — `[Settings]`

Four toggles (`RacialDrawbacks`, `DrawbackMastery`, `ThuumMelee`, `ThuumPower`) back native `TESGlobal` records stored inside your save file. Edits to those four keys in the INI apply on a **new game** by default, or on **every save load** when `ForceOnLoad = 1`. Every other key under `[Settings]` is read on startup and applies immediately to existing saves.

| Key | Default | Range / Values | Scope | What It Controls |
|---|---|---|---|---|
| `RacialDrawbacks` | `1` | `0` or `1` | Save global (`ForceOnLoad`) | `1` enables racial drawbacks and Green Pact; `0` disables drawbacks (and pauses Nord Thu'um Rekindled and Dunmer Veloth's Pyre in the current build). |
| `DrawbackMastery` | `1` | `0` or `1` | Save global (`ForceOnLoad`) | `1` enables skill and perk mastery exits; `0` keeps drawbacks at full strength (non-skill bypasses like Altmer Siphon stay active). |
| `GreenPactMode` | `0` | `0`, `1`, `2` | Live INI | `0` Block Harvesting, `1` Allow with Penalty Spell, `2` Off (also lifts forbidden-food penalty). |
| `PyreHealth` | `20` | `0` to `30` | Live INI | Health `%` at or below which Dunmer Veloth's Pyre fires once per fight (`0` turns Pyre off). |
| `ThuumCooldown` | `33` | `0` to `50` | Live INI | `%` of remaining shout recovery cut on a Nord kill, once per shout (`0` turns Thu'um Rekindled off). |
| `ThuumMelee` | `0` | `0` or `1` | Save global (`ForceOnLoad`) | Grants `+20%` all melee attack damage for `15 s` on Thu'um Rekindled (mutually exclusive with `ThuumPower` in FLICK). |
| `ThuumPower` | `1` | `0` or `1` | Save global (`ForceOnLoad`) | Grants `+25%` melee power attack damage for `15 s` on Thu'um Rekindled. |
| `Bloodthirst` | `1.5` | `0.0` to `5.0` | Live INI | Orsimer Health returned per melee hit at 10 Oath-Forged stacks (`%` of max Health without Precision; multiplied by `6.67` into `%` of hit damage with Precision, so `1.5` = `10%` of damage). `0` turns trickle off. |
| `ShehaiHits` | `3` | `2` to `6` | Live INI | Redguard blade strikes or combat dodges in stance needed to wake Shehai. |
| `ShehaiWindow` | `4.0` | `1.0` to `10.0` | Live INI | Seconds allowed between Shehai steps before the combo count resets. |
| `ShehaiGap` | `0.25` | `0.0` to `1.0` | Live INI | Minimum seconds between two blade hits that both count toward Shehai (prevents dual-wield swings from counting twice). |
| `ForceOnLoad` | `0` | `0` or `1` | Live INI | When `1`, re-applies the four save-stored globals from `[Settings]` on every save load, locking a modlist's balance down. |
| `CounterHud` | `1` | `0` or `1` | Live INI | Master toggle for the FLICK Racial Counter HUD widget. |
| `HudStyle` | `0` | `0`, `1`, `2` | Live INI | `0` Angled Bar, `1` Runic Diamonds, `2` Minimal Pips. |
| `HudBackdrop` | `1` | `0`, `1`, `2` | Live INI | `0` Off, `1` Glass Plate, `2` Soft Vignette. |
| `HudEmblem` | `1` | `0` or `1` | Live INI | Show per-race diamond emblem beside the HUD bar. |
| `HudDecayBar` | `1` | `0` or `1` | Live INI | Show decay and active buff timer micro-bar under the segments. |
| `HudLabel` | `1` | `0` or `1` | Live INI | Show ability title and numeric stack readout above the segments. |
| `HudAlwaysShow` | `0` | `0` or `1` | Live INI | Keep HUD visible out of combat at zero stacks instead of fading out. |

## Provenance.ini — `[GreenPact]`

| Key | Default | Range / Values | What It Controls |
|---|---|---|---|
| `bUseChoppableTreeList` | `1` | `0` / `1` (`true`/`false`) | Includes Woodcutting Tweaks' `ANDR_ChoppableTreeList` when that plugin is loaded. |
| `bCastPenaltySpell` | `1` | `0` / `1` (`true`/`false`) | When `GreenPactMode = 0`, also casts the `90 min` **Green Pact Broken** penalty on a refused harvest attempt. Set `0` for silent refusal. (`GreenPactMode = 1` always casts it.) |
| `fNotifyCooldown` | `4.0` | `0.0` to `60.0` | Minimum seconds between Green Pact refusal notifications. |
| `ExtraForbiddenForms` | `WoodChoppingBlock, WoodChoppingBlockSnow, DLC2WoodChoppingBlockAsh, ResourceObjectSawmill` | Comma-separated Editor IDs | Extra base objects treated as forbidden by the Green Pact. Requires powerofthree's Tweaks for Editor ID resolution. |

## Provenance.ini — Level-up attribute spreads

Each playable race sums to `30` total points across Health, Magicka, and Stamina (`0` to `50` per attribute). Vampire variants automatically inherit their living race's section unless you add a separate `[<Race>Vampire]` section, and any unlisted or custom race falls back to `[Default]`:

| Section | Health | Magicka | Stamina | Total |
|---|---:|---:|---:|---:|
| `[Default]` | `10` | `10` | `10` | `30` |
| `[ArgonianRace]` | `10` | `5` | `15` | `30` |
| `[BretonRace]` | `5` | `15` | `10` | `30` |
| `[DarkElfRace]` | `10` | `10` | `10` | `30` |
| `[HighElfRace]` | `5` | `20` | `5` | `30` |
| `[ImperialRace]` | `10` | `10` | `10` | `30` |
| `[KhajiitRace]` | `10` | `5` | `15` | `30` |
| `[NordRace]` | `15` | `5` | `10` | `30` |
| `[OrcRace]` | `20` | `5` | `5` | `30` |
| `[RedguardRace]` | `10` | `5` | `15` | `30` |
| `[WoodElfRace]` | `10` | `5` | `15` | `30` |

## Provenance_AVG.toml — Actor Value Generator counters

Skyrim's vanilla `Variable01` through `Variable09` slots are already used by vanilla adoption (`BYOH`) and popular follower frameworks. Provenance avoids colliding with any other mod by defining nine `Adaptive` extra actor values in `Data/SKSE/Plugins/ActorValueData/Provenance_AVG.toml` and scoping each `alias` strictly to `Provenance.esp` (and `Provenance - Paths of Empyrean.esp` where overridden):

| AVG Extra Value Name | Plugin-Scoped Alias | Scoped Plugins | Race & Cap |
|---|---|---|---|
| `Apo_OathForgedStacks` | `Variable01` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Orsimer (`0–10`) |
| `Apo_GreenPactStacks` | `Variable02` | `Provenance.esp` | Bosmer (`0–6`) |
| `Apo_SovngardeMettleStacks` | `Variable03` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Nord (`0–5`) |
| `Apo_HistSapStacks` | `Variable04` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Argonian (`0–4`) |
| `Apo_ResonanceStacks` | `Variable05` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Altmer (`0–5`) |
| `Apo_CinderEdgeStacks` | `Variable06` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Dunmer (`0–3`) |
| `Apo_LegionDisciplineStacks` | `Variable07` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Imperial (`0–5`) |
| `Apo_LunarRhythmStacks` | `Variable08` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Khajiit (`0–5`) |
| `Apo_DirenniRiposteStacks` | `Variable09` | `Provenance.esp`, `Provenance - Paths of Empyrean.esp` | Breton (`0–3`) |

Redguard does not need an AVG stack counter because Shehai's 3-step window lives in C++ memory; instead, Redguard optionally resolves TK Dodge Addon's `DodgeCostModifier` extra value by name at load time.

## Appendix

- **Per-save AVG resolution (`src/Racials.cpp`, `src/plugin.cpp`):** AVG assigns numeric actor-value IDs per save, so `Racials::ResolveExtraValues()` resolves every extra value by name via `RE::GetActorValueIDFromName` on every `kNewGame` and `kPostLoadGame`, never once at `kDataLoaded`.
- **Save-stored `TESGlobal` forms (`Provenance.esp`):**
  - `0x800` `Apo_Prov_Core_RacialNegativesSetting` (`1.0`)
  - `0x801` `Apo_Prov_Core_DrawbackMasterySetting` (`1.0`)
  - `0x88C` `Apo_Prov_Nord_ThuumMeleeSetting` (`0.0`)
  - `0x88D` `Apo_Prov_Nord_ThuumPowerSetting` (`1.0`)
- **Shared out-of-combat stack cooling (`include/RacialsInternal.h`):** All decaying AVG counters (Nord, Argonian, Altmer, Dunmer, Imperial, Khajiit, Orsimer, Bosmer) wait `3.0 s` out of combat (`DECAY_DELAY`) and then lose `1` stack every `1.5 s` (`DECAY_INTERVAL`). Once-per-fight crisis powers (Nord Crisis, Argonian Hist Purge, Dunmer Veloth's Pyre) re-arm after `30.0 s` continuously out of combat (`FIGHT_REARM_DELAY`). Breton's Direnni Riposte uses its own rolling `6.0 s` pause-aware timer (`RIPOSTE_DURATION`).
