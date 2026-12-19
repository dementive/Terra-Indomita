# Invictus 1.12.0.1 → Terra Indomita merge report (2026-10-30)

**Result:**
- Invictus `8dc22b2a78` (1.12.0.1) is merged into `dev-Indomita`. The previously merged upstream was `f2e32b70d1`, merged in `05307d36b` in Jan 2025.
- **Character references:** every one still resolves to the person its author meant.
- **Other references:** no province, area, region or brace problems were introduced.
- **imperator-tiger:** 1,942 errors after the merge vs 1,954 in TI before it. That's fewer errors, while bringing in 3,680 upstream commits.

How to run the next merge: [MERGING.md](MERGING.md). All per-decision logs are in `reports/`.

## Commits (on `dev-Indomita`)

| Commit | What |
|---|---|
| `5e232cf4c` | Merge tooling and ID maps (`tools/invictus_merge/`) |
| `b04f73ac5` | Repair of stale IDs that were **already broken in TI** before this merge |
| `af23e9d33` | Records translated `f2e32b70d1` as merged (`-s ours`). This establishes the merge base |
| `a582f747d` | The merge of `invictus-translated` (Invictus 1.12 in TI IDs) |
| `37804d6b1` | Post-merge fixes found by the integrity checks and imperator-tiger |
| (this report) | Report and final tooling |

`invictus-translated` is an orphan branch holding Invictus releases rewritten into TI IDs (`872427c65` = f2e32b70d1, `05cc9850e` = 1.12.0.1). Keep it: the next merge builds on it.

## 1. Repairs to pre-existing TI breakage (`b04f73ac5`)

**Character references (235 fixed; `reports/char_audit.csv`).** Each reference was resolved through `git blame` to the person meant when it was written.

| Fixed | What was wrong | Examples |
|---|---|---|
| 181 | TI references never shifted when TI's characters moved +1000 in Feb 2025 | Confucius `char:520` → `1520`; Zhao, Han and Wei royals |
| 8 | Written after the shift with old numbers, so they landed on Dudley placeholders | Lu, Yue and Song mission loc |
| 40 | Invictus references corrupted by the old `000_indomita_merge_fix.py`, restored from the Invictus base | Philip II 714 → 35 (17×); Hegesias/Anniceris 661/662 → 468/469; Darius, Cyrus, Bodmelqart, Uthiyan Chera |
| 4 | Mithridates moved by Invictus | `char:97` → 228 in TI on_actions |

Also repaired:
- Ajita (1714) sat in a block with no wrapper, so the game never defined him. The Charvaka deity pointed at 714 and now points at 1714.
- The old renumbering script was retired to `obsolete/`.

**Province IDs, tags and areas in lines TI inherited from Invictus and never edited:**
- 545 province IDs, 81 tags and 11 area/region names were translated to TI's map.
- Example: South Arabia missions pointed at `p:8847` (Invictus Jadis), which is a Chinese province on TI's map. It is now TI's 11229.

## 2. The merge (`a582f747d`)

### ID translation of Invictus content
- **Provinces:** TI's map is Invictus's world rescaled about 0.52×. The province map (`maps/provinces.csv`) was built from a local affine fit on the 7,924 provinces with the same ID and colour (median error 11.5 px), plus unique-name matching near the projected position.
  - 1,356 province references in Invictus 1.12 content were rewritten with high confidence, 46 at low or medium confidence (review list below).
  - Province-name loc for renumbered provinces stays TI's.
- **Tags (`maps/tags.csv`):**
  - Invictus `SIC` (Sicyon) → `SYC`, `ELY` (Elesycia) → `ELS`.
  - The 11 tags TI reused map to TI's hosts: `AMA`→`X16`, `NAS`→`NSM`, `SA0..4`→`ST0..4`, etc. Also `RAY`→`TM6` and `SHN`→`SHT`.
- **Areas/regions (`maps/areas_regions.csv`):** e.g. `shan_area`→`halin_area`, `syrtis_area`→`soda_area`, `bohemia_area`→`bohemia_region`, `himalayan_region`→`xiyu_region`.
- **Characters:** no translation needed. Invictus owns IDs below 1516; its new 551–578 replace Dudley placeholders.
- **Treasures:** ID 867 was TI's Beast of Achelous but Invictus's new Boar's Head Carnyx. TI's moved to 1056 (TI treasures now live at 1000+).

### Conflicts
98 files conflicted (about 430 hunks). They were resolved this way:
- Whitespace-only hunks were dropped automatically.
- Keyed 3-way merges per block, field and loc key (`semantic_merge.py`; `reports/semantic_conflicts.csv`):
  - 1,138 Invictus additions were taken.
  - 254 fields both sides changed kept TI's value.
  - 29 AI-weight blocks took Invictus's rework.
- Three review passes followed (`reports/review_A_balance.md`, `review_B_content.md`, `review_C_military_religion_culture.md`):
  - **Balance:** 108 inventions TI had moved between groups received Invictus's AI weights. TI's unclosed `}` in `00_religious_inventions.txt` (broken since TI commit `278e80578`) is fixed.
  - **Content:**
    - TI's Fezzan missions had a missing `}` that nested every task after task_15. Fixed, and Invictus's Fezzan potentials are applied.
    - The amber decisions were rebuilt with TI's pattern.
    - `me_tasm.30` now targets the Yamama provinces.
  - **Military, religion and culture:** levy totals are back to 1.0, and `levy_enetoi` is restored (it was broken in TI). Unit abilities and deity effects were merged.
- **GUI:**
  - The lobby takes Invictus's new nation-tab system, plus a new **East Asia** tab (TI's 25 Chinese, Korean and Japanese mission nations), selected by default.
  - Invictus tags inside GUI files were translated.

### Setup data (`setup_merge.py`, `setup_fixups.py`)
- `setup/provinces`: 575 province blocks took Invictus's field changes. TI wins on fields both sides changed.
- Invictus `00_default.txt` was merged per entity into TI's split `setup/main/01_families.txt` and `02_*.txt`:
  - 564 additions and 154 deletions.
  - 49 `own_control_core` lists merged as sets.
- **Invictus's 35-tag cull:**
  - Applied to the 27 countries TI never customised.
  - TI kept the 8 it had customised: ARC, ORG, PTA, KAO, PYK, KIO, VRI and TEN. Their `countries.txt` registrations were restored.
- **Ownership:** where the two sides disagreed, TI's existing owner keeps the province (41 cases).
- **Dropped countries:** 9 new Invictus Saharan countries (ATA, ATL, SOI, MOB, ZKO, SFY, EIN, NGT, PHU) have no land on TI's map, so their setup was removed.
- **Siculi (SCU):** keeps TI's land, because Invictus moved it onto a province TI doesn't have.

### Files TI replaced with its own versions
- **Defines:** 27 Invictus define changes were ported into `common/defines/00_defines.txt`. `MAX_RECON_DISTANCE_NAVY` is 1802, Invictus's 3500 ("Italy → Albion") scaled to TI's map.
- **Hardcoded modifiers:** Invictus's changes were ported into `common/modifiers/00_hardcoded.txt`.
- **Military traditions:** only 3 compatible Invictus value tweaks were ported into TI's `ti*` traditions. Invictus's AI weights there targeted modifiers TI had removed.
- **Duplicate definitions:** 29 cases where both mods override the same vanilla effect, trigger or office were reduced to one copy (`reports/dedupe_defs.csv`).
- **Chinese culture group:** Invictus's new `common/cultures/01_chinese.txt` was dropped. It redefined the `chinese` culture group with only `qin` and would have deleted TI's 12 Chinese cultures.

## 3. Post-merge fixes (`37804d6b1`, `reports/postmerge_fixes.csv`)
- **Invictus's own stale character IDs, now fixed in TI:**
  - `dhe_mithridates` and bloodlines `char:97` → 228 (Mithridates).
  - Alexander IV's ruler term 291 → 557.
  - Eumenes loc 408 → 431.
- **Restored definitions** that the merge lost or that Invictus deleted while content still uses them: trait `comradely`, TI heritage `ciusan_heritage`, and event picture `alis_ubbo_greek_soldiers`.
- **Invictus names mapped to TI's:** culture group `scythian_east` → `sarmatian_group`, culture `pyu` → `piaoyue`, and the Parthian march regions.
- **References to inventions and laws TI removed:** remapped where TI has an equivalent, otherwise neutralised.
- **Invasion events:** the pulses for TI-deleted `events/invasions.txt` are disabled.
- **Loc:**
  - Two murmur3 loc-key hash collisions are resolved.
  - Stale `CAS`/`MOB`/`MAN` names that would have mislabelled Invictus countries are removed.
  - Lost loc keys are restored.
- **`ti18_indiantxt` → `ti18_indian.txt`:** without the `.txt` extension, the game never loaded TI's Indian military traditions.

## 4. Validation

| Check | Result |
|---|---|
| Character identity (`audit_chars.py check`, 2,948 refs) | 0 references point at a different person. The 17 rows flagged are reviewed false positives: Invictus renamed the character (same birth date), or the row is a repair commit's own target. |
| Province refs (`check_integrity.py`) | 0 new undefined |
| Area/region refs | 0 new; 6 pre-existing TI region refs fixed |
| Duplicate character IDs | 0 |
| Brace balance | 0 new; 2 pre-existing fixed (plus Fezzan and religious inventions, fixed during review) |
| Every key/definition/event Invictus added since the last merge | Present in the merged tree: 15,807 loc keys, 4,537 definitions, 1,808 events |
| imperator-tiger (English loc) | Errors 1,954 → 1,942. Of 1,030 new findings, 947 also exist in Invictus 1.12 itself. 83 are merge-induced (63 warnings). The 3 remaining error types are listed under "Left as is" |
| Game boot | See section 6 |

## 5. Needs your judgement

1. **Kios (KIO) and the Mithridatid state (MIT) both exist.** TI kept KIO because it had edited it (culture/religion). Invictus replaced KIO with MIT. The other 7 kept culled countries (ARC, ORG, PTA, KAO, PYK, VRI, TEN) had similarly small TI tweaks.
2. **Low/medium-confidence province mappings used by Invictus content** are flagged in `reports/vendor_8dc22b2a78.csv`. They are mostly where TI redrew the land:
   - Burma: Myitnge, Mongmit, Bahmo, Tagaung (`form_pong` / `form_piaoyue`);
   - Nubia: Seiga, Shoshoba;
   - Sicily: Tissa → Centuripae;
   - the Cyrene desert.
3. **`himalayan_region` → `xiyu_region`.** By province count it splits 43 to Xiyu and 34 to Tibet. Used by Tayuan and Parthian content.
4. **Invictus work not carried over because TI deleted the files:**
   - `events/invasions.txt` (Invictus rewrote about 900 lines);
   - the Roman "Eastern Glory" missions;
   - the old Invictus military traditions.
5. **From the reviews:**
   - **Balance:**
     - `dictatorship_step_3` AI weight is now 0 (Invictus's).
     - Theatres can't be built: they require deleted `agressive_expansion_monthly_decay_inv_3` (pre-existing TI bug). *Fixed in section 8.*
     - `pilum_inv` is undefined (pre-existing). *Fixed in section 8.*
     - ~~12 inventions have no AI weight~~ 13; fixed in section 9.
   - **Content:**
     - horde_conquest `conquer_cost` kept TI's 0 (base −0.1, Invictus 0.6).
     - TI's laws in `03_military.txt`/`04_naval.txt` lack Invictus 1.12's changes: maritime `num_of_port_building >= 1`, reform unlock `num_of_cities >= 25`, and the Carthage unlock.
     - Sparta's state-investment trigger fix.
     - Korkei (6912) produces wootz steel in TI but is targeted by the new gemstones decision.
   - **Military, religion and culture:**
     - ~~TI has no `grain` trade good~~ This was a false alarm. `grain` is defined on the first line of `00_TI_goods.txt`, right after the BOM, which the scan missed.
     - Invictus horses add light-cavalry discipline.
     - Invictus moved AI road building and AI state investment into scripts. Check that they cover TI-only areas such as China, and TI's extra investment buttons.
     - Invictus-style levies were added for new cultures.
     - ~~`yuezhi` has no levy~~ It inherits `levy_steppes_east` from TI's `saka_g` group.
6. **TI's Indian military traditions now load for the first time** (the `ti18` rename). Please playtest Indian nations.
7. **Treasure 504** is TI's `treasure_turdetanian_bull`, whose loc is commented out in both mods. Invictus has `treasure_turdetanian_reliefs_iberic` there.

## 6. Game boot test
Both builds loaded the game; `error.log` from each run was compared with `errorlog_diff.py`, which ignores timestamps and line numbers. The merged run's log also covers a played session, so its runtime errors have no counterpart in the baseline run, which only reached the main menu. Results:
- **Pre-merge baseline:** 2,938 log lines. **Merged build:** 2,734.
- **New at setup, fixed in a follow-up commit:**
  - Two subjects with two overlords: DOD (EGY/KSH) and BMB. TI's subject relations win.
  - Defensive-league members with culled tags.
  - Treasure 59 owned twice. It stays with PTA.
  - A road between non-adjacent provinces (1873–1874).
- **Pre-existing in TI, not caused by the merge:**
  - *(Fixed in section 8.)* **Hundred Schools deities fail to load.** `setup/main/deities/01_hundredschools.txt` fails to parse ("Unexpected token ﻿deity_manager"), so `deity:omen_suntzu` and `omen_confucius` don't resolve in TI's Chinese missions.
  - **Family lookups fail.** 113 failures before the merge, 98 after. TI reused Invictus family IDs: 10, 46, 47 and 304 were renamed, 82, 91–93 and 500 deleted, and TI's Chinese royal families sit on 1000–1006, which Invictus uses for its Galatian families. So `c:SPA.fam:Eurypontid`, `c:PAP.fam:Pylaemenid`, the Galatian families and others resolve to nothing.
  - *(Fixed in section 8.)* **`cchinese_administration_laws`** is a typo in `02_countries.txt`.
  - **Two engine assertions,** `TagID < NDefines::NGame::TAG_LIMIT` and `IsSynchronizedAI()`.
- **"Invalid Deity" messages for the new Invictus countries KOR, KOM, ZEL and MAN.** *(Fixed in section 9.)*

## Left as is
- `lepontic_colonia_scope_20_percent_svalue` is referenced only by Invictus loc. TI deleted the script value along with Invictus's Barbaricum mission values.
- `num_of_tribal_farm_building` / `num_of_tribal_mine_building` were already in TI's Fezzan and Albion missions before the merge.

## 7. Follow-ups after the merge
- **"Emperor of China" window:** the wars-overview button that opens it was shown to every player, and the window shows the player's own ruler (Egypt saw Ptolemaios). It's now limited to countries in the Mandate of Heaven system. This was a pre-existing TI bug.
- **Family IDs** (`fix_families.py`, `reports/fix_families.csv`). TI had reused Invictus family IDs:
  - 30 TI families (the Chinese, Korean and Japanese royal houses) moved +1000 to 2000–2029, with their country links updated.
  - Invictus's families came back at their own IDs:
    - Eurypontid (10), Ozbaalid (46) and Baalshillemi (47), where TI had renamed them;
    - Edescid (304) and Helladis (91) for Selge;
    - the Galatian families (1000–1006), where TI's Chinese houses had sat;
    - Teukrid (92), Orontids (93) and Pylaemenid (500), which were missing.
  - Their countries' `family =` links were restored.
  - Kios's link to the Mithridatid family (now Invictus's MIT) was removed.
  - Every `c:TAG.fam:Key` reference now resolves. The exceptions are 4 that are also broken or commented out in Invictus 1.12: Amyntid, Frataraka, Hannid and `al`.
- **Pharaoh headdress on Chinese and Japanese rulers** (`remap_dna.py`, `reports/remap_dna.csv`). Character DNA stores hairstyles by template number. Index 18 was `japanese_hairstyles` when TI made its East Asian characters; the January 2025 merge gave 18 to Invictus's `egyptian_pharaoh_hairstyles` and moved Japanese to 19. Yan of Zhou (1621), Korei of Yamato (1635) and Ping of Chu (1708) are back on `japanese_hairstyles`. No other TI DNA uses a moved template, and Invictus's characters use the same indices in both mods.

## 8. Bug fixes from the play-test error log
Source: `error.log` from a played session, compared with a boot of Invictus 1.12 alone so that only TI's errors count. Most were older than this merge. A menu-only boot afterwards shows 21 of the 121 targeted error lines left, all listed under "Still open" below. Errors that only happen during play (missing tooltips, deity setup) need a played session to confirm.

**Setup and deities**
- Hundred Schools deities load again. `01_hundredschools.txt` was the only deity setup file saved with a BOM, which the setup reader rejects.
- Wei's `cchinese_administration_laws` typo.
- **Deity database IDs are another ID space.** TI and Invictus number 22 deities differently (Nhialic and Voxite are 3000+/3050+ in TI, 2000+/2050+ in Invictus). Nothing uses those numbers today; translate them like provinces if Invictus content starts to.
- Atarsamain and Rekem (Nabataean missions) are restored at Invictus's IDs 822 and 823, with Anbay moved to 824. The January 2025 merge had dropped them, and this merge read that as a TI deletion. Athtar again allows South Arabian cultures, as in Invictus.
- Removed 5 holy sites naming gods that don't exist (provinces 3401, 1555, 6747, 6769, 6787). Invictus had already removed one of them.
- Removed `LPR` and `LAL` from `setup/countries/countries.txt`. Neither has a setup block or a country file, and Invictus 1.12 dropped both.

**Buildings, inventions, laws**
- 17 building `potential` blocks checked `owner` on unowned provinces (34 errors). They're now guarded with `exists = owner`.
- The theatre and Emishi task 14 required a deleted invention. Both now require `global_unrest_inv_4` (Exported Drama), the oratory keystone for same-culture happiness. *Your call if you'd prefer another.*
- The harbour's `num_of_commerce_building > 2` never worked, because that trigger only exists for buildings defined earlier in the file. Harbours have always ignored it, so it's commented out. Moving `harbour_building` below `commerce_building` would restore it but changes the building order.
- `well_building_cost` is now `aqueduct_building_cost`, and the Yan reservoir task now needs `aqueduct_building`. TI replaced Wells and Reservoirs with Sanitation Works in 2024-09.
- Removed dead `pilum_inv` references and fixed the Sewers, bureaucracy-law and slave-raid tooltips. The `05_admin.txt` legion checks now work in country scope.
- Defines: fixed the `WRONG_RELIGION_HAPPNESS` typo, and added the two `MACRO_BUILDER_CAN_OVERLORD_*` colours missing from TI's old copy of `00_graphics.txt`.
- Levies: Nivkh and Tungusic use `levy_huimo` instead of `levy_yi`, `levy_indo_germanic` is ported from Invictus, and the default levy's nonexistent `militia` is now `light_infantry`.
- Heritage: the pre-2.0 `clan_retinue_size` is now `levy_size_multiplier = 0.025`. *This is a balance guess.*

**Military traditions**
- Fixed three dependencies:
  - Aksum Jewish 2 had a stale extra `requires`.
  - Celtic Britannic 4 linked across trees.
  - Armenian 4 required a bonus that never existed. The requirement is removed, so it stays a root, as it has played until now.
- `naval_raiding.txt` checked trees that don't exist (`*_philosophy_2`). It now checks TI's trees.
- The Nubian Jewish Diaspora now creates the 2 Hebrew freemen per city it was meant to.
- The Roman `border_forts` variable is now set when the bonus activates.
- The Persian decision unlock (the `trigger_else` chain) now works.
- `administration_law_3_mon` is now `centralized_bureaucracy`.
- The Decimation ability used `every_sub_unit`, which is an effect, as a trigger, and checked an invention on the unit instead of its owner.
- Missions: the Chu task no longer needs a removed sword tradition, and Scythia task 15 now needs `bactrian_path_5`, the root of TI's steppe tree.

**Missions, events, decisions**
- The tribal buildings TI removed in 2025-10 are gone from the Fezzan, Albion, Bohemia, Saxonia and Getae missions. Tribal Getae can use Sparring Grounds in place of barracks.
- Fixed two typos from TI's "hotfix 2": `limit = {c` (Qin) and an empty `has_office =` (Chinese empire).
- Culture and area names:
  - `pyu` → `piaoyue`, including Form Piaoyue.
  - `pyu_area` → `beikthano_area`.
  - `scythian_east` → `sarmatian_group` in Legia, Form Scythia and Miletos. Form Scythia could never fire before.
  - `daxinabeishan_area` → `daxianbeishan_east_area` (Donghu).
- A blank `trade_goods =` in `has_farmabale_trade_good_trigger` swallowed the wine check.
- Disabled `trade_good_events.1` to `.10` in the 5-year pulse. Those Invictus events never existed in TI, and they check variables TI's decisions don't set.
- Removed the Gerrha dates decision, which TI deliberately deleted in 2024. A later merge brought it back without its modifier.

**Localization**
- Restored or added about 30 missing keys, including:
  - the minable trade goods tooltip (118 errors);
  - tradition unlock requirements;
  - Jain flavor modifiers;
  - Colchis, Diadochi and Fugandulu text;
  - India law tooltips.
- Fixed two broken lines in `replace/laws_l_english.yml`.
- Fixed 7 invalid GUI anchors (`top|center` → `top|hcenter`).

**Still open (after the follow-up hardening pass)**
- **Rare investment-event state-scope errors.** A 5-year headless run still hit 1-3 `events/state_improvement.txt` errors where a scheduled investment event's saved state target was already invalid (`State NOT VALID [0]`). The same path can hit the vanilla AI investment events (`.1`-`.4`) as well as TI's administration/manpower/academic/civ events (`.19`/`.21`/`.23`/`.25`), so it is an engine/timing issue in the investment flow rather than one broken button; left unchanged to preserve the AI investment behaviour.
- **Harmless log noise.** The error log still contains the vanilla duplicate `food_percentage` trigger token, 36 "variable set but never used" warnings (achievement/unlock/tradition flags), `dlc` supported-version noise, two engine assertions, one invalid great-work material, and two headless-only `pth_dhe_govslider_loc`/`parthia_dhe_1_loc` custom-loc warnings (the Parthia decision description evaluates `Player.MakeScope`; in a real player session the player country is valid).
- 8 impassable provinces log missing city locators (5278, 5299, 5380, 5970, 5971, 5981, 7296, 7801). This is harmless.
- **Roman/Carthaginian senate objectives** were mapped onto TI's replacement laws in the earlier error-log commit `85d87be37`; no longer open.
## 9. Headless AI play test (`headless_test.py`)
`imperator.exe -nographics -handsoff` lets the AI play 10 game years with no window. TI and Invictus 1.12 were each run this way, and the error logs compared with line numbers ignored. All 7 checks in `headless/ti_checks.txt` passed: Hundred Schools and Nabataean deities exist, Wei has its law, and KOR, KOM, ZEL and MAN exist with cities. Fixed from the TI-only errors; a second 10-year run confirmed each is gone (TI-only errors 549 → 382, the rest varying with what the AI does):
- **Pantheons of KOR, KOM, ZEL and MAN.** TI countries have 6 pantheon slots (adding justice and wisdom); these 4 came from Invictus with 4 gods each. The game filled the empty slots with random gods that failed their checks. Added: Corinth Hades and Athena; Comana Sipylene and Berecyntia; Zela Haurvatat and Ameretat; Anabura Kakasbos and Cybele. All 47 pantheons now have one god per category.
- **Chinese unification points** (`ti_mandate_effects.txt`). The variable only existed for countries that got the "Turmoil in China" event, so the monthly check failed for the rest (50 errors in 10 years). It's now created when missing. Ezo's 5 points were also outside their `is_subject_of` check, so every Chinese country got them once whether or not Ezo was its subject.
- **Decimation ability.** Its AI weight checked the unit's legion for every army (227 errors); now guarded with `exists = legion`, as is the start effect.
- **Invictus AI changes are kept.** Of the 42 AI script files Invictus 1.12 changed, 38 match it exactly; the other 4 differ only where references to things TI lacks are disabled. 343 of the 576 AI weights Invictus changed in other files match it in place, one governor policy has Invictus's change plus a TI rule, and the rest are inventions (117 deleted by TI's rework; 312 of the 325 that remain, matched by name, are Invictus's). The last 13 inventions had no `ai_will_do` in TI at all (dropped before this merge); they now have Invictus 1.12's weights. A 3-year headless run shows no errors from them.

Left alone, because the code is identical to Invictus and only the game state differs:
- the Diadochi Caria event releasing countries that aren't PRY subjects;
- (The Tylos and Ionian praetor checks were later guarded in section 10 so they no longer log context-switch errors.)
- the Albania mission's Tplis governor check;
- the Dahae belligerency variable (later guarded against unset variables in section 10).

## Upstream (Invictus) bugs found
These are worth reporting to Invictus. They're fixed in TI but still present in 1.12.0.1:
- `events/dhe/dhe_mithridates.txt` and `events/bloodlines_startup_events.txt` use `char:97` for Mithridates, who is now 228.
- In `setup/post_character/00_default.txt`, Alexander IV's `ruler_term` uses 291 (now Vakhsuvar); he is 557.
- In `antigonid_missions_events_l_english.yml`, the Eumenes reference uses 408 (now Diotimos); he is 431.
- `me_epirus_2_magna.txt` triggers `me_epirus_2_magna.333` five times, and `revolt_events_inv.txt` triggers `revolt_events.4`. Neither event exists.
- `me_diadochi_empire.txt` references province 9768, and `me_patauion_02.txt` province 33595. Neither exists in Invictus.

## 10. Release-hardening follow-up

Applied after the original merge report, preferring fixes that keep behaviour unchanged when the relevant variable/scope is present:

**Script safety and runtime errors**
- Guarded every unguarded `global_var:acting_as_ashoka` dereference with `has_global_variable = acting_as_ashoka` (`common/missions/02_lankan_missions.txt`, `02_mauryan_missions_01_prevention.txt`, `common/on_action/on_character_death_inv.txt`, `common/wargoals/00_default_inv.txt`, `events/flavor_maurya.txt`, `events/mission_events/me_lanka.txt`, `me_maurya.txt`).
- Consolidated the five `on_game_initialized` blocks into the single canonical block in `common/on_action/on_game_initialized_inv_1_0.txt` (keeps the winning effect and now contains the full union: 4 `on_actions` and 139 startup events, including the 10 vanilla/legacy events from `00_specific_from_code.txt`; duplicate blocks removed from `00_specific_from_code.txt`, `AGE_pulses.txt`, `on_game_init_TI.txt` and `inv_te_specific_from_code.txt`).
- Guarded the remaining `global_var:acting_as_ashoka` portrait references in `events/flavor_maurya.txt` (`flavor_maurya.5`/`.6` triggers) and `events/mission_events/me_maurya.txt` (`me_maurya_collapse.5` trigger), and added `is_alive = yes` to the `add_friend = global_var:acting_as_ashoka` checks in `events/mission_events/me_lanka.txt`.
- `common/scripted_guis/AGE_sguis.txt`: `check_age_objectives` now calls `init_ages_variables` when `hellenic_obj_one` is missing, avoiding unset-variable errors before the monthly pulse/on_game_init.
- Guarded `job_holder:office_praetor` scope switches in `01_ionian_group.txt` and `02_tylos_missions.txt` with `exists = job_holder:...` + `trigger_if`/`trigger_else = { always = no }`.
- Removed dead checks for variables whose source inventions were deleted: `archimedes_notebook` (three `allow` branches in `00_martial_inventions.txt`, leaving `tag = SYR`) and `improved_naval_siege` (`capture_port.txt`, `port_assault.txt`, keeping the previous else values). Removed the dead `civic_foreign_2b` line in `06_integration.txt`.
- Rare event-scope guards: `flavor_cilicia.1` saves the renamed country scope before `change_country_tag` and uses it in the overlord/`set_conquered_by` blocks; `dhe_achaean_league.4` drops a duplicate `make_subject` and guards it with `is_subject = no`, `.5.b` is hidden when the old overlord already shares a war with the former subject; `me_arseka.0103.b`/`.0104.a` skip `declare_war_with_wargoal` when EDT is already a war participant; `ip_monarchy.66` guards `exists = governor`; `05_jomon_ezo_missions.txt` task 10 checks `exists = state` before `state_improvement_military_trigger`; `01_albania_mission.txt` guards the p:1612/p:1667 `state.governor_or_ruler` chains; `00_aaa_pth_dahae_belligerency.txt` checks `has_variable = dahae_belligerency_var`; `me_carthage_invasion.txt` skips `set_owned_by` when the province already has that owner.
- Added `events/influence.txt` as a vanilla override guarding the `influence.6` `after` `set_home_country` with `is_alive = yes` (the sell-into-slavery death option killed the target first).

**Events, decisions, missions, localization**
- `me_chinese_empire.txt` 1000->1001->1002->1003->1004 chain triggers fixed from 1101-1104; `me_hcp_02.01/.02` typos -> `me_hcp_02.1/.2`; Epirus `.333` triggers replaced with the upstream `end_truce`/`add_to_war` fix (matching Invictus `a0ae7d035`); stale `revolt_events.4` triggers removed; dangling `me_sapmi.1300` and `me_honshu.30` triggers removed; `me_louland.18` and `me_yue_state.1200` events added with localization (matching their mission tooltips).
- Removed 11 duplicate TI `study_*_ways_of_war` decisions where Invictus wins; renamed TI's steppe decision to `study_eastern_steppe_ways_of_war` (it uses `eastern_steppe_influence`); added missing localization for 13 TI-only study decisions (26 keys).
- `ti13_persian.txt`: removed the dead `trigger_else_if` checking never-set `iranian_influence` and changed `has_variable = iranian_influence` to `persian_influence`.
- Added 11 missing invention loc names/descriptions to `localization/replace/ti_inventions_l_english.yml` and renamed the `egyptian_irrigation` definition to `egyptian_irrigation_inv` to match its existing loc key.

**Removed-invention remapping**
- `gw_effect_martial_education_inv` -> `global_cohort_recruit_speed_inv`; `gw_effect_finesse_education_inv` -> `research_points_modifier_inv_3`; `gw_effect_charisma_education_inv` -> `relation_inv_3`; `gw_effect_slave_work_inv` -> `global_slaves_output_inv_3`; `gw_effect_culture_expansion_inv` -> `citizen_promotion_cost_modifier_inv`; `agressive_expansion_impact_inv_2` -> `agressive_expansion_impact_inv_3`; `global_defensive_inv_2` -> `global_defensive_inv_3` (great-work gates + Gordyene mission).
- `archimedes_death_ray_inv` -> `archimedes_ray_inv` (`port_assault.txt`); `freemen_promotion_cost_modifier_inv` -> `global_slaves_output_inv_4` (`12_slaves.txt`); `intervene_inv` -> `tribute_income_modifier_inv_1` (`offer_protection.txt`); `recruit_mercenary_inv` -> `always = no # TI has no recruit_mercenary_inv` (`bribe_mercenary_button.txt`, consistent with earlier post-merge fixes).
- `subject_opinions_inv_1` -> `subject_opinions_inv_3` (Albania task 19); `global_monthly_state_loyalty_inv` -> `monthly_governor_wage_inv` (Colchis/Iberia, plus `reduced_governor_tt` text); `heavy_cavalry_discipline_inv` -> `saddle_inv` (Tasm task 9); `pirate_spawn_chance_inv_2` -> `navy_movement_speed_inv` (Etruria task 14, plus `tacking_invention_tt` text); `paphlagonian_rock_cut_tombs_inv` -> `stability_inv_3` and `paphlagonian_lion_guards_inv` -> `omen_power_inv_4` (Paphlagonia task 12); `thracian_metalworking_inv` -> `illyrian_fishing_nets_inv` (Thracian smithy decision).

**Static and release-readiness sweep**
- Fixed the missing closing brace in `setup/main/deities/01_natic.txt` (all `.txt` files now balance), the Ateste tooltip's nonexistent `p:33595` -> `p:3595` in `me_patauion_02.30`, and the Kyinda event's `goto_location` from impassable `p:9768` -> `p:7968` in `me_diadochi_empire_events.315`.
- Replaced removed `sarmatia_europea_region` with its TI successor `scythia_region` in the three Mithridates arrival/Pergamon effects in `common/scripted_effects/00_event_effects.txt` (all nine vanilla areas moved to `scythia_region`).
- Sweep results: every `.txt` balances brackets; all localization files have BOM; `check_integrity.py` reports 0 undefined provinces and no live undefined areas/regions (only commented-out `troas_area`/`owari_area`/`tsuma_area` and `libya_region` references, plus dynamic `PREV`/`owner` false positives, remain); static scan finds 0 live `trigger_event` references to undefined events.

**Second-review additions**
- Restored the correct Mithridates character scope in `on_game_initialized` (`char:97` -> `char:228`, Mithridates Ktistes) and allowed the `kios_start_flag` achievement/Form Pontus flag to be set for both `MIT` and TI's playable `KIO`.
- Removed remaining references to deleted/undefined laws: dropped the impossible `formalized_industry_law_tribal` requirement from the Scythia Greek-stance mission task 6 (which made its finale unreachable), removed the dead `formalized_industry_law_tribal` branch in `BUI_slaves_needed.txt`, the always-true `personal_loyalty_law` term in `ach_tribal_concord`, and the dead `domestic_law_4`/`qin_harsh_punishment` governor-policy AI modifier.

**Third-review additions**
- Removed the remaining dead study decisions from `culture_decisions/integrated_culture_decisions_inv.txt` (`study_afro_arabian_ways_of_war` and `study_steppe_ways_of_war`): both set influence variables no TI military tradition consumes, and they duplicated working TI study decisions. Every remaining study decision's influence variable is consumed by a TI tradition (or is TI's own `study_diadochi_ways_of_war`).
- Guarded the two remaining unguarded `governor` scope switches and the event trigger/portrait selection in `ip_monarchy.66` (`events/internal_politics_monarchy.txt`), and guarded the vacant `office_pontifex`/`office_tribune_of_the_soldiers` checks in Tylos tasks 3 and 13 (`common/missions/02_tylos_missions.txt`).
- Added `trigger_else = { always = no }` to all five `scope:italiote_threat_scope` `trigger_if` limits in `me_epirus_2_magna.txt` (including the pre-existing block at `.33`), so an unset threat scope can no longer fall through to an invalid `end_truce`.

**Fifth-review additions**
- Filled `me_louland_18_desc`/`me_louland_18.a` in `localization/english/missions/loulan_missions_l_english.yml` so the new Loulan task-18 completion event no longer shows a blank description and option.
- Confirmed `events/influence.txt` differs from installed vanilla `events/influence.txt` only in the intended `influence.6` `is_alive = yes` guard, `tutorial.1` exists in vanilla `events/tutorial.txt`, and the two 1-year engine assertions are `TagID < NDefines::NGame::TAG_LIMIT` and `IsSynchronizedAI()`.

**Second-audit series (reviews 6-10)**
- Five further independent read-only audits (Qwen3.8 Flash, GLM-5.3-Flash, MiniMax M3.1 Flash, MiMo-V2.6-Flash, Hy4 Flash) all returned ready or ready-with-caveats with no release blockers.
- Clarified `on_game_initialized`: the `char:228 = { move_country = c:PRY }` line absent from the single canonical block only ever existed in the pre-commit `00_specific_from_code.txt` copy, which sorted before and lost to `on_game_initialized_inv_1_0.txt`; the winning effect never had it, so dropping it is a no-op for TI (where Mithridates Ktistes belongs to `MIT`).
- Fresh 1-year headless run at exact HEAD `8521d91fe` (`ti_final_head_check_1y`): all 9 scripted checks plus `ti_probe_year_451` passed; `error.log` had 44 entries of the same known benign noise (one fewer because the removed `zz_ti_merge_test.mod` no longer contributes a DLC supported-version line).
- Follow-up cleanup fixed the pre-existing content and scope issues found in the audits:
  - `yuezhi_heritage` now resolves to TI's `YEZ` definition in `00_acb_country_specific.txt` (removed the shadowing `YZI` duplicate from `00_country_specific.txt`).
  - Renamed the Agama duplicate deity to `deity_kartikeya_agama` with matching localization so the Hindu `deity_kartikeya` survives.
  - Fixed `add_*_splendor_tt` so it grants (not "loses") and added the missing `remove_*_splendor_tt` keys.
  - Removed shadowed duplicates while preserving live behavior: 32 shadowed trait duplicates in `00_more_personalities.txt`; duplicate heritage/modifier/price/scripted-effect/scripted-trigger definitions across `common/`; the duplicate `persia` province-name group (`parthian.txt`); and identical duplicate entries in `01_fuchite.txt`, `00_acb_china.txt` and the trade-good triggers.
  - Deduplicated 114 earlier lines in `localization/replace/ti_inventions_l_english.yml` (keeping the later correct copy) and 132 same-file duplicate localization keys across 21 English files (keeping the live last occurrence; retained all `l_english:` headers).
  - Restored vanilla's `scope:former_ruler` around `clear_befriending_var_effect` in `00_specific_from_code.txt`, added `culture_group:miao` to `is_chinese_culture_group_trigger` in `ti_triggers.txt`, removed no-op `exists = this` guards in `naval_raiding.txt`, and removed the unused malformed `FMO_error_suppression.txt` event and its `fix_variable_error` helper.
  - Removed the five unguarded conditional-scope portraits in `me_epirus_2_magna.txt` (events `.3`, `.24`, `.25`), and guarded all 14 `clan_chief_one`/`clan_chief_two` option effects plus the five second-chief selection blocks in `me_arvernia.txt`.
  - Replaced the `decisions/indo_greek_kingdom.txt` placeholder with a UTF-8-BOM comment stub.
- Post-fix 1-year headless run (`ti_postfix_check3_1y`): all 9 scripted checks passed and `error.log` returned to the 44-entry benign baseline (2 duplicate `food_percentage`, 4 headless/mod DLC lines, 35 set-but-unused variable warnings, 2 engine assertions, 1 invalid material). The rare `state_improvement.txt` invalid-state timing error remains engine/vanilla-shared.

**Verification**
- Final 1-year headless run after all edits: 45 error-log entries, all pre-existing benign noise (2 `food_percentage` duplicate-token lines, 5 `dlc` lines, 36 set-but-never-used variable warnings, 2 engine assertions, 1 invalid material). All 9 scripted checks passed. Re-verified after the static sweep (`ti_release_1y`): identical 45 entries and all 9 checks pass.
- 5-year headless run (`ti_final_5y`): 50 entries, all 9 checks passed. Zero acting_as_ashoka, AGE_sguis, praetor, stale used-variable, dangling-invention, unwritten-event or fixed event-scope errors; remaining are the benign items above, 2 headless-only Parthia loc warnings, and 3 rare `state_improvement.txt` state-scope events listed under Still open. `me_carthage_invasion.txt` was guarded after that run and a follow-up 1-year run re-verified load and all 9 checks.

## 11. Final release audit (three Muse Ember rounds) and safe performance pass

Done on top of `e37f380b7` before the final release, with three independent read-only Muse Ember audits and a full 5-year trigger profile.

**Round 1 audit fixes**
- Samnium marriage options: `scope:sam_marry_local_girl_tt` -> `scope:sam_marriage_scope` (both events).
- Patavi revolt: `set_controller` now targets the saved country `scope:patavi_patavium_country`, not the variable name.
- Dumnonia `.17` and Icenia `.11` civil wars: leader/general selection fixed (leader first; general excludes leader), and the half-province/claim/character transfers moved into the confront option after `start_civil_war` with an employer-save guard matching the Argos pattern. Getae `.12` lost its copy-pasted dead Icenia civil-war immediate (its options are deification/government only).
- Duplicate `super_decentralized_law_two` in the council law group renamed to `tribal_council_default_law` with English localization; `super_decentralized_law_two` remains solely the military law.
- Carthage `republican_mediterranean_car_1` faction-impact block renamed from duplicate `_car_2`; duplicate vanilla-valued `lex_porcia` in `00_ROM.txt` removed (judicial law version kept).
- Missing-scope portrait/goto fixes: `dhe_macedon.15`, `dhe_dde_pyrrhus.23`, `me_tayuan_ferghana.3006`, `me_macedon_1_legacy.61`, `me_armenia.20`, `rel_flavor_kemetic.8`, `me_patauion_02.56`, `senate_objectives.10`, five Buddhist events and `me_egypt_3_empire.14` (`scope:current_ruler` -> `current_ruler`); removed the invalid `character_events.34` portrait.
- Removed two dead malformed scripted effects (`mac_5_tribe_effect`, `gm_5_bartering_portrait_effect`) and fixed remaining unguarded `dhe_slave.2` governor switches (all four options) plus removed unguarded governor portraits in `dhe_slave.1`/`.2`; `dhe_slave.1` options all now require `exists = governor`.
- Added missing deity database entries: 11530-11538 for nine Hundred Schools deities, 759 for Ninshubur, 1559 for Nethuns. Fixed all mismatched/missing English deity localization keys (Ninshubur, Pinikir/Pinigir, Shuqamuna, Mater Matuta, Anuket, Heryshaf, Ifri, Steppes Nat, Jasin Pha, Tai Lang; Manichaean Krishna/Bardaisan) and fixed `deity_manichaean_krishna` self-trigger.
- Deduplicated same-file localization keys in `localization/replace/laws_l_english.yml`, `localization/replace/offices_l_english.yml` and one German mission file (keeping live last occurrences); fixed wrong-winner localization for `cr_carthage_invasion_missions.17` and `flavor_gaul.46`; removed the duplicate `flavor_gaul.47-53` block from `00_TODO`.
- Fixed setup province 5962 modifier typo (`generic__spawn_place` -> `generic_barbarian_spawn_place`), moved `l_english:` to line 1 in three mission loc files, fixed literal `/n/n` escapes in two descriptions.

**Round 2/3 fixes**
- Completed `dhe_slave` governor guards after the 5-year run exposed `.1.c` (`dhe_slave.1` four options + portrait); guarded `friend_rival.11` targeter effects (`exists` + `is_alive` re-check at execution).
- Added `events/office_events.txt` vanilla override guarding `office.1` targeter `add_friend`/`add_rival`/loyalty effects against a dead `scope:targeter` (fixes base-game `add_rival scope was dead`).
- Restored original evaluation order for `subjugate_maldives_decision.potential` with a `p:10598 = { has_owner = yes }` guard.
- Fixed German Pinikir loc keys/reference, completed English Pinikir self-reference, fixed Meskilak's apotheosis tooltip key suffix, removed remaining conditional portraits in Icenia/Dumnonia/Tayuan, and added a Tayuan `tay_allycountry` fallback (`random_country` with opinion >= 70) so its description scope resolves for distant-ally/subject paths.

**Safe performance pass** (based on `reports/terra_indomita.md`, measured with IRSE `diagnostics.trigger_profile` over 5 years, 450-455)
- Applied and kept: reordering `generic_mission_conquer_region.potential` gates before the neighbor/region scan (45,973.6 ms -> 42,421.6 ms in the final run); unique-tag `any_country` scans in Turdetania/Crete/Saxonia aborts changed to `exists = c:TAG` + `c:TAG = { ... }` (their abort blocks dropped out of the profile top-500 entirely; baseline ~4.4 s combined).
- Measured regressions reverted/avoided: generic home infrastructure gate reorder (5.17 s -> 6.83 s in a test run) restored to original order; Maldives decision reorder restored to original order with owner guard.
- Final 5-year profile run (`terra-indomita-tp-final-450-5y`): 589.5M trigger evaluations, 230.4 s trigger CPU (baseline 234.1 s), 20.5 s effects; top block generic conquer 42.4 s (18.4%); overall wall 216.6 s vs 214.0 s baseline (within single-run noise). No dhe_slave or office_events errors; remaining log entries are known benign (2 rare `state_improvement` state-scope events, 2 Parthia headless loc warnings, and the 44-entry load/assertion baseline).
- Final verification after the last `friend_rival.11` guard: 1-year headless run `ti_final_release_check_1y` passes all 9 scripted checks, `error.log` 44 entries (known benign baseline), 0 brace errors, all loc BOMs present, 0 same-file duplicate loc keys, 0 missing deity loc keys, all touched files CRLF/BOM-conformant.

## 12. Final pre-ship audit series (three further Muse Ember rounds)

Done after commit `2c76478af` as the last release check. Three fresh independent read-only Muse Ember audits (reports `terra_indomita_muse_review_1.md`, `_2.md`, `_3.md`) verified the prior fixes and scanned the whole tree for remaining release defects. The mod worktree changed only under the existing merge/audit workflow.

**Round 1 fixes (all applied and verified in Round 2)**
- Removed conflicting duplicate setup-province definitions: Saharan 9432-9460 from `00_fezzan_region.txt` (correct 9432-9454 in `00_mobei_region.txt` and 9455-9460 in `00_xiyu_region.txt` survive), 9468 (`Mona/Anglesey`) from `00_britain_region.txt`, 7801 (`Kallipolis`) from `00_greece_region.txt`, 9469 (`Khamir`) from `00_persis_region.txt` (correct `Yidge` in `00_mobei_region.txt` survives), and deleted `00_bohemia_area.txt` (duplicate of `00_bohemia_region.txt`; 3911 keeps the region copy with `trade_goods="flint"`). All 12,890 setup province IDs now have 0 semantically conflicting duplicate definitions (the remaining duplicated river IDs are token-identical).
- Added missing English law names/descriptions for all 309 TI laws: the 20 Indian caste laws, 3 Jewish monarchy judicial laws, `tribal_law_code`, and desc-only `lex_maenia`/`proto_legalist_law`/`organized_levies`/`wang_mang_freedom` in `localization/replace/laws_l_english.yml`; no defined law lacks a name or desc key.
- Removed duplicate `decisions/tier_2_formables/form_piaoyue.txt` (tier-1 kept, with its `natic_flavor.1` event) and removed duplicate `form_piaoyue`/`PIY*` loc from `flavorization_l_english.yml` so the surviving tier-1 text wins.
- Removed duplicate decisions `convert_to_uralic_pantheon`/`convert_to_chinese_religions` from `decisions/religious_conversion.txt` (TI versions kept) and duplicate scripted GUIs `is_obsessive`/`is_intelligent`/`is_polymath`/`is_scholar` from `give_up_claims.txt` (kept in `BUI_triggers.txt`). Deleted debug `march_colour_debug_decision` from `decisions/parthia_decisions.txt`. Removed dead ARM `poptype_rights` blocks referencing undefined `phasiane`/`van` cultures.
- Added missing decision loc for `reinstate_eblaite_gods` (+desc), `convert_to_satsana_phi_religion` (+desc alias), `latin_rights_desc`, and `divided_roman_empire_traditions_desc`.
- Added missing `tribal_court_building` (+desc) building loc. Added names/descriptions for 17 applied modifiers (`zhou_*`, `center_of_indian_culture`, `jubilant_jainism`, `marvelous_moism`, `arseka_invigorated_shipyards`, `mint_man_good_modifier`, `barbarian_fury_discipline`, `has_collapsed_tribe_crisis*`, `rise_and_rise_again`, `greek_terrain_phalanx`, `released_country_mil_tradition_3_ai_mod`). Added `jomon_honshu_missions_task_30` (+desc), `fezzani_mission_01_task_19_DESC`, `qin_01_shan_yang_task_20/21_DESC`, fixed `mauryan_reconquest_task_6_DESCc` -> `_DESC`, and removed empty `pontocaspian_sea_river_region` loc (restoring `Ponto-Caspia`).
- Guarded remaining `events/friend_rival.txt` option/immediate targeter effects (`.1/.2/.3/.4/.13`), guarded `events/flavor_maurya.txt` `scope:current_high_priest` with `exists`, and guarded `events/office_events.txt` is the earlier vanilla `office.1` guard (from `2c76478af`).
- Final Round 1 verification: 1-year headless run passed all 9 scripted checks with the baseline 44-entry `error.log`.

**Round 2 fixes (all applied and verified in Round 3)**
- Added missing name/desc loc for the disjoint set of 19 modifiers (`africa_tortoiseshell_mod`, 16 sibling trade-good modifiers, `olgassus_royal_treasury`, `province_diminishment_starvation_lighthouse`).
- Renamed 10 mission-task description keys from lowercase `_desc` to the universal `_DESC` convention (`mauryan_collapse_prevention_task_2`-`_10`, `thebes_missions_01_restoration_task_18`).
- Added `land_tithe_desc` text (later reverted to empty per final owner policy below). Later `land_tithe_desc` is intentionally left empty in `localization/replace/laws_l_english.yml` to preserve the original scripter state; no raw key is shown because the key exists.
- Round 2 verification: 1-year headless run passed all 9 scripted checks with baseline 44-entry `error.log`.

**Round 3 findings and owner-approved disposition**
- Round 3 found 0 Blockers and all prior fixes correct. It reported one Important (`me_seleukid_03_anatolia.1-.18` event localization absent from TI loc; note installed vanilla English has these keys in `seleukid_missions_events_l_english .yml`, while the report scanned TI-active loc) and five Minor groups, all localization-only: 16 empty law descs, 17 empty decision descs, 70 empty mission-task descs, 170 empty event loc values (scaffold series etc), and 3 modifier entries (`last_bastion_mod` missing; `released_country_mil_tradition_1/2_ai_mod` empty).
- Per the owner's final direction, **no localization was written for events** (so Round 3 I1 and M4 event locs are intentionally left untouched), and **existing empty localization values are left empty** to stay true to the scripter's intent (blank descriptions/options show blank, not raw keys). The only Round 3 change is adding the missing `last_bastion_mod: "Last Bastion"` name key in `localization/english/modifiers_inv_1_0_l_english.yml` to prevent a raw key; no description was invented. Previously added `land_tithe_desc` text and the `te_christianity.71.d` event option name/loc were reverted to keep event/empty-loc policy consistent.
- Final verification after all changes: 1-year headless run `ti_muse_final_check_1y` passes all 9 scripted checks; `error.log` has the 44-entry known-benign baseline; brace balance 0, all `.yml` BOMs present, 0 same-file duplicate loc keys, `git diff --check` clean.

## 13. Headed 10-year verification and crash/edge-case hardening

Ran Terra-Indomita `450 -> 460.1.1` (10 game years) headed with the renderer on and a graceful close, using the shipped `irse_core.dll` (`9ec4def5d6df5928`).

### Release-blocking crash found and fixed
- The first headed run crashed at ~456.8 in `CInviteToDefensiveLeagueAction` writing into the global read-only null relation-status object. `setup/main/02_diplomacy.txt` listed `TRZ` in two defensive leagues at once (stale `SNP/AMS/TRZ` block plus the merged `KRS/TRZ` league). Removed the stale duplicate `SNP/AMS/TRZ` block (Invictus keeps only the SNP-AMS alliance and KRS-TRZ league).

### Additional script-edge guards found by the 10-year runs
- `events/roman_conquest.txt` + `common/scripted_effects/ti_roman_conquest_fix.txt`: Gallic exodus effect used `p:142.area` (now `pisae_area` after the map remap) instead of `area:ariminum_area`; added TI-local corrected effect and call inside the owning condition.
- `events/mission_events/me_chu.txt`: guard AI `declare_war_with_wargoal` when already fighting alongside the target in a war.
- `events/mission_events/me_messapia.txt`: guard `make_subject` (event .23) when a dependency already exists.
- `events/mission_events/me_tayuan.txt`: clear any office held by `scope:tayuan_explorer` before `create_unit` assigns him as commander.
- `events/flavor_cyprus.txt`: skip `set_conquered_by` for provinces already owned by Soloi.
- `events/dhe/dhe_diadochi.txt`: guard `release_subject` calls on unset/non-overlord scopes, and guard `is_war_leader` white-peace loops against wars not containing the second country.
- `events/dhe/dhe_macedon.txt` / `events/mission_events/Epirus Pre-Order Pack`: not changed; see residual caveats below.
- `events/mission_events/me_rhodes.txt`: `exists = commander` before the commander trigger.
- `common/missions/02_odrysia_missions_01_freedom.txt`, `events/mission_events/me_odrysia.txt`: guard `overlord` effects with `is_subject = yes` / `root = { is_subject = yes }`.
- `events/rise_of_the_family.txt`: handle republics with fewer than three parties or created candidates without a party; guard `random_party` selection and `add_party_conviction`/`add_party_approval`/`character_party` uses.
- `common/scripted_effects/CFT_scripted_effects.txt`: guard `monthly_perk_distribution_effect` against a dead country or missing ruler before `root.current_ruler` access.
- `events/mission_events/me_phoenicia.txt`: skip `make_subject` when target is already a subject.
- `events/religion_flavor/rel_flavor_kemetic.txt`: guard `tekh_province` festival modifier when scope is unset.
- `events/mission_events/Epirus Pre-Order Pack/me_epirus_2_magna.txt`: guard self-war declarations in event .9.
- `events/mission_events/me_cappadocia.txt`: guard `overlord` trigger_event when independent.
- `common/ambitions/01_schemes.txt`: guard `is_friend = employer.current_ruler` with `exists = employer` and `exists = current_ruler`.
- `events/senate_objectives.txt`: require `exists = scope:sen_obj_app_mem_gen_party` before comparing governor party (appointment agenda scope can be unset at abort).
- `common/missions/02_fezzani_missions_01.txt`: use direct `hidden:p:9957.state` for task 203 improvement check.
- `events/desecration.txt`: skip self-opinion in `desecration.1.a`.
- `events/mission_events/me_joseon.txt`: only `set_capital = p:8801` when the country owns it.
- `events/mission_events/me_messapia.txt` + `common/scripted_effects/00_mission_effects_inv_1_0.txt`: guard `samnium_war_rep_var` read in the shown tooltip path.
- `events/mission_events/me_turdetania_01_generic.txt`: add option triggers for missing peaceful/warlike politician scopes.
- `events/mission_events/me_messapia.txt`, `me_tayuan.txt`, etc. verified with brace/BOM checks and `git diff --check` clean.
- Added guarded vanilla-path overrides `events/country_diplomacy.txt` (`friendly_character_foreign`/`root` option effects) and `events/dip_friends_rivals_events.txt` (`dip_friends_rivals.3` requires a valid overlord/ruler).

### Final headed run
- Run label `ti_headed_10y_final6` (Terra-Indomita, start 450, 10 years, windowed with renderer, graceful close): reached `460.1.1`, exit code 0, `ending: closed`, wall 512 s.
- All 13 scripted tests OK; IRSE `host identity OK`, `perf: applied=10 failed=0`, verify counters (decision_skip, event_queue, interaction_skip, relation_scan, scripted_gui_skip, trade_route_memo) all 0.
- Residual `error.log`: startup baseline warnings/assertion noise (`TagID < TAG_LIMIT`, `IsSynchronizedAI`, invalid material), 9 accepted rare `events/state_improvement.txt` invalid-state timing errors, and 2 rare edge-case script logs (`me_pontus.2224` war-leader white peace / `dhe_macedon.7` civil war refusal). No crashes, no IRSE failures, no missing-localization or duplicate-key errors.
