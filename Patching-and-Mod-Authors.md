# Patching and Mod Authors

## In short

Provenance keeps all racial mechanics on clean ESL records with deterministic FormIDs and zero Papyrus scripts. This page documents every record contract, conflict point, and extension hook for patch makers and modlist authors.

## Patching `RACE` records (visuals, morphs, High Poly Head)

Any mod that edits playable `RACE` records (High Poly Head, racial morph overhauls, body/skeleton patches, or Synthesis facegen output) will conflict with `Provenance.esp` on all twenty living and vampire playable races. To keep both mods intact, forward these subrecords from `Provenance.esp` into your winning patch:

- **`FULL` and `DESC`:** display names (`Dunmer`, `Altmer`, `Bosmer`, etc.) and character-creation summaries.
- **`DATA`:** `Starting Health`, `Starting Magicka`, `Starting Stamina`, `Base Carry Weight`, `Health/Magicka/Stamina Regen`, `Unarmed Damage`, `Unarmed Reach`, `Male Height`, `Female Height`, `Skill Boosts`, and racial flags.
- **`SPLO` (`Actor Effects`):** keep each race's `Apo_Prov_<Race>_Ab` ability and vanilla resistance passives (`RaceNord`, `RaceBreton`, `RaceDarkElf`, `RaceWoodElf`, `RaceArgonianResistDisease`, `AbArgonianWaterbreathing`), and keep vanilla Greater Powers (`PowerNordBattleCry`, `RaceOrcBerserk`, etc.), `AbHighElfMagicka`, `RaceImperial`, `RaceKhajiitClaws`, and `RaceRedguard` removed.
- **`KWDA` (`Keywords`):** keep `GreenPact` (`Provenance.esp|0xD0C`) on `WoodElfRace` and `WoodElfRaceVampire` so Bosmer followers remain bound by the Green Pact.

## Patching `Player`, `GMST`, `wardAbsorb`, and loading screens

Four non-`RACE` vanilla overrides in `Provenance.esp` deserve explicit attention in conflict resolution:

| Record | FormID | What Provenance Changes | Why It Matters |
|---|---|---|---|
| `NPC_ Player` | `00000007` | Sets Health/Magicka/Stamina Offsets to `0` and removes `Flames` and `Healing`. | Base attributes come wholly from `RACE` `DATA`; leaving vanilla `+50` offsets inflates every starting pool by `50`. |
| `GMST iAVDSkillStart` & `fLegendarySkillResetValue` | `Provenance.esp` `0x802`, `0x803` | Both set to `0` (vanilla is `15`). | Provenance's `+10` Major and `+5` Minor boosts sit on top of `iAVDSkillStart`. Modlists that intentionally override starting skill baselines can override these two `GMST`s downstream. |
| `PERK wardAbsorb` | `00068BCC` | Raises Entry Point 0 (`Mod Ward Magicka Absorption Pct`) priority from `0` to `1` (both in `Provenance.esp` and in `Provenance - Paths of Empyrean.esp`, carrying forward PoE's `0.75` value). | Ensures `wardAbsorb` evaluates before Breton's priority `0` `Set Value 1.0`, so Bretons with `Ward Absorb` get `100%` while non-Bretons keep vanilla `25%` or PoE's `75%`. |
| `LSCR RacialPowers*` | `00104ABE–00104AC6`, `0010E70D` | Rewrites all ten racial loading screens to match Provenance's mechanics. | Safe to override downstream if your modlist uses a custom loading-screen pack. |

## Extending Provenance without editing `Provenance.esp`

- **Custom playable races (level-up spreads):** add a `[<RaceEditorID>]` section with `Health`, `Magicka`, and `Stamina` keys to `Data/SKSE/Plugins/Provenance.ini`. It appears automatically on the FLICK `Level-Up Attributes` tab at next launch. Vampire variants (`<RaceEditorID>Vampire`) inherit the living section unless named separately.
- **Extra forbidden Green Pact objects:** append Editor IDs to `[GreenPact] ExtraForbiddenForms` in `Provenance.ini`, or add forms to `Apo_Prov_Bosmer_ForbiddenPlantsList` (`0xD0D`), `ForbiddenTreesList` (`0xD0E`), `ForbiddenIngredientsList` (`0xD0F`), or `VeggieFoodsList` (`0xD10`) via a patch or FormList Manipulator.
- **Extra bloodless enemies for Orsimer Bloodthirst:** add races, actor bases, keywords, or factions to `Apo_Prov_Orsimer_BloodlessList` (`0xC07`). The DLL checks direct race/actor matches first, then `HasKeyword` and `IsInFaction` across list entries.
- **Extra hostile Shouts for Nord `+15%` magnitude/duration:** add `SPEL` shout-effect records to `Apo_Prov_Nord_HostileShoutsList` (`0x88B`).
- **Overriding perks that read AVG counters:** if your patch overrides any `Apo_Prov_*` `PERK` or `SPEL` record that tests `Variable01–09`, add your patch plugin's filename to the corresponding `plugins = [...]` array in `Provenance_AVG.toml` (or drop a sibling AVG TOML) so AVG redirects the `Variable0X` alias inside your plugin too.

## Appendix

### FormID allocation map (`Provenance.esp`, ESL)

Every record uses a fixed local FormID block so patches never break across rebuilds:

| Local Range | Subsystem | Key Records |
|---|---|---|
| `0x800–0x805` | Core | `0x800` `RacialNegativesSetting`, `0x801` `DrawbackMasterySetting`, `0x802–0x803` `GMST`s, `0x804–0x805` `OnryoDreadEffect/Spell` |
| `0x880–0x88D` | Nord | `0x880` `Ab`, `0x882` `MettlePerk`, `0x885` `CrisisSpell`, `0x888` `ThuumRekindledSpell`, `0x88A` `ThuumRekindledPerk`, `0x88B` `HostileShoutsList`, `0x88C–0x88D` `Thuum` globals |
| `0x900–0x913` | Argonian | `0x900` `Ab`, `0x902` `HistSapPerk`, `0x90A` `PotionHealSpell`, `0x90C` `CorrosiveVenomSpell`, `0x910` `CrisisPurgeSpell` |
| `0x980–0x988` | Altmer | `0x980` `Ab`, `0x982` `ResonancePerk`, `0x985` `ConvergenceSpell`, `0x987` `RefundSpell` |
| `0xA00–0xA1C` | Dunmer | `0xA00` `Ab`, `0xA02` `FlamePerk`, `0xA04` `AshBrandBuffSpell`, `0xA06–0xA08` `AshBrandHitSpell1–3`, `0xA0C–0xA0E` `PyreSpell1–3`, `0xA13–0xA15` `PyreDamageSpell1–3`, `0xA17/0xA19/0xA1B` `CinderCarrySpell1–3` |
| `0xA80–0xA8B` | Imperial | `0xA80` `Ab`, `0xA82` `LegionPerk`, `0xA85` `RiposteSelfSpell`, `0xA87` `RiposteShatterSpell`, `0xA89` `RiposteRallySpell` |
| `0xB00–0xB10` | Khajiit | `0xB00` `Ab`, `0xB02` `RhythmPerk`, `0xB07` `PounceSpell`, `0xB09` `BleedSpell`, `0xB0B/0xB0D/0xB0F` `ArteryRendSelf/Damage/StaggerSpell` |
| `0xB80–0xB8B` | Breton | `0xB80` `Ab`, `0xB82` `RipostePerk`, `0xB84` `CounterSealSelfSpell`, `0xB87` `CounterSealTargetSpell`, `0xB8A` `CarrySpell` |
| `0xC00–0xC08` | Orsimer | `0xC00` `Ab`, `0xC02` `OathForgedPerk`, `0xC03` `BloodthirstHealSpell`, `0xC05` `PariahSpell`, `0xC07` `BloodlessList`, `0xC08` `BloodthirstGoreSound` |
| `0xC80–0xC84` | Redguard | `0xC80` `Ab`, `0xC82` `GambitPerk`, `0xC83` `ShehaiSpell` |
| `0xD00–0xD10` | Bosmer | `0xD00` `Ab`, `0xD02` `GreenPactPerk`, `0xD03` `MarkSpell`, `0xD06` `PactStaminaSpell`, `0xD08` `OathPenaltySpell`, `0xD0A` `OathPenaltyPerk`, `0xD0B` `OathBrokenMsg`, `0xD0C` `GreenPact` `KYWD`, `0xD0D–0xD10` `FLST`s |

All active self-cast and touch payload `SPEL` records set `SPIT` flag `0x200000` (`No Absorb/Reflect`) so `100%` Spell Absorption never swallows Provenance's own buffs, restores, or finishers. Every `Apo_Prov_<Race>_*Effect` perk carrier on `Apo_Prov_<Race>_Ab` carries `GetIsReference PlayerRef (00000014) == 1` so NPCs of that race receive base stats and resistances without running player-only loops.

### Complete SKSE hook & relocation table

| Subsystem | Target | Hook Type | 1.5.97 (SE) | 1.6.1170 (AE) | 1.7.104 (AE) |
|---|---|---|---|---|---|
| Main update tick (`src/Racials.cpp`) | Main loop update call | `write_call<5>` | `35565 + 0x748` | `36564 + 0xC26` | `36564 + 0xC38` |
| Crosshair prompt (`src/GreenPact.cpp`) | `HUDData` `AddMessage` call | `write_call<5>` | `39535 + 0x289` | `40621 + 0x280` | `40621 + 0x280` |
| Green Pact activation (`src/GreenPact.cpp`) | `TESFlora`, `TESObjectTREE`, `TESObjectACTI`, `TESFurniture` | vfunc `0x37` (`VTABLE[0]`) | CommonLib vtable | CommonLib vtable | CommonLib vtable |
| Level-up spread (`src/LevelUpHook.cpp`) | `ConfirmLevelUpAttributeCallback` | vfunc `0x1` (`VTABLE[0]`) | CommonLib vtable | CommonLib vtable | CommonLib vtable |
| Breton innate absorb (`src/races/Breton.cpp`) | `PlayerCharacter::VTABLE[4]` (`MagicTarget::CheckAbsorb`) | vfunc `0x0B` | CommonLib vtable | CommonLib vtable | CommonLib vtable |
| Breton silence (`src/races/Breton.cpp`) | `ActorMagicCaster::VTABLE[0]` (`CheckCast`) | vfunc `0x0A` | CommonLib vtable | CommonLib vtable | CommonLib vtable |
| Engine AV% call (`src/Racials.cpp`) | `Actor::GetActorValuePercentage` | Direct call | `36347` | `37337` | `37337` |
| HUD notification (`include/Notify.h`) | `DebugNotification` | Direct call | `52050` | `52933` | `52933` |
