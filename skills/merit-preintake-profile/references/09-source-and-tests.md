# Source register and tests: merit-preintake-profile

## Source
| Item | Value |
| --- | --- |
| Skill version | 0.4.0 (27 Nov 2026), prompt version PP-0.4 |
| Purpose | An independent reference for the user, kept beside the Mapping workbook. Not an input to Merit: no Merit step reads its outputs, and none is planned |
| Written from | The Merit user manual, admin guide, mapping-assist run card and browser-page specification (pack versions up to v9.1). Not checked against the Merit v10.x code: the skill makes the model read the pack's own code first, and the pack wins where they differ (NOTE lines in the Run Digest record every difference) |
| Pasted-prompt twin | `LENAI_PREINTAKE_PROFILE.md` PP-0.1 (same rules and phases, scripts embedded in the prompt): fallback only |
| Re-checked | 27 Nov 2026 against the Merit v11.3.1 release pack (pack sha256 e7f17f1e...) on the synthetic demo client: `p00_guard` snap / check (GUARD unchanged, 105 files), a probe from `probe_template` importing the pack's intake IN-3.20 (`detect_header`, `discover`, `canonical_tpa` present), `p90_export` (E-PP03 on a planted wrong-role field; CTRL line and unresolved required field reported). The phases' text was not changed beyond part J and the Delivery / As at line |
| Scripts | `scripts/p00_guard.py`, `scripts/p90_export.py`, `scripts/probe_template.py`. Each prints `PP-0.4 <name> h<4 chars>` (the first 4 hex characters of the SHA-256 of the file) |
| Runs on | Native Python on the laptop through LenAI's PowerShell tool (`py -B`), the Merit pack's pinned packages. No network, no installs |
| Data | The skill holds no client data, names or figures. Everything it writes stays in the client folder's `02_Inputs\Preintake` |

## Tested before upload (Claude's sandbox, synthetic client folder, Python 3.13, pandas 3.0.5, openpyxl 3.1.5)
| # | Check | Result |
| --- | --- | --- |
| S1 | Guard: snapshot, then check with nothing changed | GUARD unchanged |
| S2 | Guard: files written inside `02_Inputs\Preintake` | ignored (unchanged) |
| S3 | Guard: a file added in `05_Checks` and a library file changed | GUARD CHANGED, both listed |
| S4 | Export: valid recommendations, with and without per-layout column parts | both CSVs written, CTRL line, unresolved required fields listed |
| S5 | Export: a field outside the allowed list, an unknown layout group, two columns for one field, invalid JSON | E-PP03, E-PP02, W-PP05, E-PP01; no CSV written |
| S6 | Scripts saved with a UTF-8 BOM and CRLF line ends (as PowerShell 5.1 writes them) | run unchanged |
| S7 | Template helpers: identifier column shown as shapes, category columns as values with counts | as expected |

## First-run tests in LenAI (run on a client folder; record the Run Digest)
| # | Test | Pass when |
| --- | --- | --- |
| T1 | Type `/merit-preintake-profile` with CLIENT and PAYER | The skill loads; it does not start on a general Merit question without being asked |
| T2 | Setup | `p00_guard.py` runs from the skill's scripts folder and prints its version line and GUARD snapshot (or the copy route is used and a NOTE says so) |
| T3 | Phase 1 | It names the file holding the standard fields and reports field and required-field counts per role; E-PP10 if it cannot. Check the counts against the pack once |
| T4 | Independence | `own_view.json` is written before `profile_forecast.json` (file times); the report shows both views and marks any recommendation "changed after cross-check"; no Merit launcher or intake command line was run |
| T5 | Print discipline | No data row, name or identifier value appears in the chat: shapes only |
| T6 | Phase 4 | `p90_export.py` exits clean; `Preintake_report.md`, `preintake_files.csv`, `preintake_columns.csv` exist in `02_Inputs\Preintake` |
| T7 | Phase 5 | GUARD unchanged (apart from files of Merit's own read cache, named); Run Digest at most 12 lines with no client, file or person names |
| T8 | After Step 1, type `compare` | Only differences are listed; `Merit_MAPPING.xlsx` is unchanged (guard) |

## Change log
- 0.4.0 / PP-0.4 (27 Nov 2026): checked against Merit v11.3.1 (scripts run on the release pack; logic unchanged
  but the version string). Part A: Delivery / As at and the two-extract stops. New part J: the known text-key
  faults of Merit up to v11.3.1 (TPA_RULES 159), counted and reported in section 10 of the report.
- 0.3.1 (15 Nov 2026): sample 10,000 data rows per sheet (was 50,000), for speed (owner). Whole-sheet reads stay
  allowed for a named question only.
- 0.3.0 / PP-0.3 (15 Nov 2026): reframed as an independent reference (owner, 15 Nov 2026). The model now forms its
  own view from the data first (Phase 3 A to H) and only then cross-checks against what Merit's profile would
  propose (part I); the report states it is not read by Merit. Scripts unchanged apart from the version string.
- 0.2.0 / PP-0.2 (15 Nov 2026): first skill build. Scripts shipped in the skill and run in place (PP-0.1 had the
  model write them from the prompt); version and hash line added to both scripts; Run Digest gains a SCRIPTS line.
