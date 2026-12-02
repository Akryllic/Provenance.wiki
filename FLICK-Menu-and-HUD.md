# FLICK Menu and HUD

## In short

With FLICK installed, pressing `F7` opens four Provenance pages and unlocks a draggable, scalable Racial Counter HUD widget. Every menu edit writes straight back to `Data/SKSE/Plugins/Provenance.ini`, so modlist authors can tune settings in game and ship the resulting INI.

## The four FLICK menu pages

Open FLICK (`F7`) and select the **Provenance** group to reach four pages:

### My Bloodline

Displays a live character summary card showing your detected race, vampire status, base attributes, carry weight, active level-up spread, and active racial perks alongside a live ability status strip (current stack count, active crisis or finisher state, Blood Ritual mode for Altmer, stance readout for Redguard, silenced enemy count for Breton, or oath-broken state for Bosmer).

Below the status strip, **Racial Drawbacks & Earned Mastery** lists every drawback for your race with live colour-coded status pills and trained-skill progress bars:

- **UNCONDITIONED:** drawback is active at full strength; bar tracks progress toward the closest halve or overcome skill gate.
- **HALVED / HALVED (SIPHON):** drawback is cut in half by a skill, perk, segmented heavy cuirass, or Altmer Siphon; bar tracks progress toward overcoming it.
- **SUPPRESSED (BOUND WEAPON / 3 METTLE):** drawback is bypassed right now by an active weapon or combat state.
- **OVERCOME / OVERCOME (PERK):** drawback is cleared permanently.
- **OFF:** drawbacks are disabled globally (or Green Pact is set to Off).

A tag in the section header reports whether `Provenance - Paths of Empyrean.esp` is active alongside `PathsOfEmpyrean.esp`.

### Gameplay & Balance

Controls every live balance toggle, per-race slider, and HUD preference:

- **Drawback System:** `Racial Drawbacks`, `Drawback Mastery Progression`, and the 3-mode `Bosmer Green Pact` dropdown (`Block Harvesting`, `Allow with Penalty Spell`, `Off`).
- **Dunmer:** `Veloth's Pyre` Health trigger slider (`0%` to `30%`, default `20%`; `0` disables).
- **Nord:** `Thu'um Rekindled` cooldown cut slider (`0%` to `50%`, default `33%`; `0` disables) and mutually exclusive checkboxes for `Melee & Power Attacks` (`ThuumMelee`, default off) vs. `Power Attacks Only` (`ThuumPower`, default on).
- **Redguard:** `Shehai steps` (`2` to `6`, default `3`), `Shehai window` (`1.0 s` to `10.0 s`, default `4.0 s`), and `Shehai blow gap` (`0.00 s` to `1.00 s`, default `0.25 s`).
- **Orsimer:** `Bloodthirst` slider (`0.0%` to `5.0%` in tenths, default `1.5%`; `0` disables) with a live readout showing whether Precision is driving Bloodthirst off hit damage (`~10%` at 10 stacks by default) or max Health.
- **HUD:** master toggle (`Racial Counter`), `Counter Style`, `Backdrop`, `Race Emblem`, `Decay & Buff Timer Bar`, `Counter Label & Readout`, and `Always Show`.
- **Reset to Defaults:** restores every gameplay and HUD option to the shipped INI defaults.

### Level-Up Attributes

Displays a five-column table (`Race`, `Health`, `Magicka`, `Stamina`, `Total`) for `[Default]` plus every race section found in `Provenance.ini`. Each slider spans `0` to `50` and highlights the standard `30 pts` total in green (amber when custom). Changes save on release and apply on your next level-up; **Reset All to Defaults** restores all sections to Provenance's 30-point spreads.

### Diagnostics

Built-in troubleshooting tools for players and patch makers:

- **Crosshair (Green Pact Inspector):** inspects whatever sits under your crosshair—printing base FormID, FormType, harvested produce, list matches, and final allow/refuse verdict.
- **Shouts (Recovery Inspector):** displays live voice recovery time, record word recovery, shout name, word index, voice state, and elapsed time.
- **Stack Override Testers:** sliders and Apply buttons to set any of the nine AVG stack counters directly for testing perk tiers or HUD layouts.
- **Logging:** switches `Provenance.log` between `info`, `debug`, and `trace` live, and arms one-shot **Hit Log** or **Dodge Tag Log** captures (`1` to `100` events) at `info` level without enabling full debug logging.

## Racial Counter HUD widget

The built-in HUD widget sits centered above the Health bar by default and fades out `1.0 s` after combat ends and all stacks and buff timers clear (unless `Always Show` is enabled). While `F7` is open, the widget previews sample stacks so you can drag, resize, and test styles live.

All visual options write directly to `[Settings]` in `Provenance.ini`:

| Option | INI Key | Choices | Default |
|---|---|---|---|
| **Racial Counter** | `CounterHud` | `0` Off, `1` On | `1` |
| **Counter Style** | `HudStyle` | `0` Angled Bar, `1` Runic Diamonds, `2` Minimal Pips | `0` |
| **Backdrop** | `HudBackdrop` | `0` Off, `1` Glass Plate, `2` Soft Vignette | `1` |
| **Race Emblem** | `HudEmblem` | `0` Hidden, `1` Shown | `1` |
| **Decay & Buff Timer Bar** | `HudDecayBar` | `0` Hidden, `1` Shown | `1` |
| **Counter Label & Readout** | `HudLabel` | `0` Hidden, `1` Shown | `1` |
| **Always Show** | `HudAlwaysShow` | `0` Fade out when idle, `1` Always visible | `0` |

Each race gets its own emblem glyph, base/peak/crisis colour palette, stack cap, and crisis title:

| Race | Default HUD Title | Crisis / Active Buff Title | Max Segments | Special Marker |
|---|---|---|---|---|
| **Imperial** | `LEGION DISCIPLINE` | `IMPERIAL FORMATION` | `5` | 10 s Rally timer at 0 stacks |
| **Nord** | `SOVNGARDE'S METTLE` | `CRISIS SURGE` | `5` | Notch after segment 3 (shake-off threshold) |
| **Breton** | `DIRENNI RIPOSTE` | `WARD RIPOSTE READY` | `3` | 6 s rolling stack expiry bar |
| **Redguard** | `ANSEI'S GAMBIT` | `SHEHAI MANIFESTED` | `3` (matches `ShehaiHits`) | Combo window bar / 5 s Shehai buff bar |
| **Altmer** | `AETHERIAL RESONANCE` | `RESONANCE PEAK` | `5` | Convergence active carry-over bar |
| **Dunmer** | `CINDER-EDGE` | `VELOTH'S PYRE` | `3` | Ash-Brand 5 s bar / Pyre 20 s crisis bar |
| **Bosmer** | `GREEN PACT` | `MARK OF THE HORN` | `6` | 6 s Mark of the Horn bar on live quarry |
| **Orsimer** | `OATH-FORGED` | `UNBROKEN PARIAH` | `10` | 5 s Unbroken Pariah stagger-immunity bar |
| **Khajiit** | `RHYTHM OF JONE & JODE` | `JONE'S POUNCE` | `5` | 4 s Pounce speed buff bar |
| **Argonian** | `HIST-SAP SURGE` | `HIST AWAKENED` | `4` | 6 s Hist Awakening crisis pulse bar |

## Appendix

- **Threading model (`src/Menu.cpp`, `src/Hud.cpp`):** FLICK renders on its own draw thread. `MyBloodlinePage` dispatches at most one SKSE main-thread task every `250 ms` to build an immutable `Card` snapshot and swap a mutex-guarded `std::shared_ptr<const Card>`. Every button or toggle that mutates game state (`TESGlobal`, `ClearBosmerOathPenalty`, debug stack overrides) runs inside `SKSE::GetTaskInterface()->AddTask`.
- **Atomic HUD handoff (`src/Hud.cpp`):** `TickHud` updates on the main thread every `0.1 s` and packs counter type, value, max, notch, flags, and 10-bit timer fraction into one `std::atomic<std::uint64_t>` so `CounterWidget::Draw` never reads a torn state or touches Skyrim forms.
- **Typeface atlas:** Labels render from the pre-baked straight-alpha glyph atlas at `Data/Interface/Provenance/arcane_atlas.png` (Arcane Nine by Chequered Ink, 100% Free). If the PNG fails to load, `Hud.cpp` falls back cleanly to FLICK's bold font.
