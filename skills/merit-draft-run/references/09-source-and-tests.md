# Source register and tests: merit-draft-run

## Source
| Item | Value |
| --- | --- |
| Skill version | 0.3.0 (27 Nov 2026), prompt and script version UD-0.3 |
| Purpose | An unattended DRAFT run of Merit for a first look at a client's numbers. It works in a copy of the client folder; the result is unreviewed and not for quotation |
| Written against | Merit v10.5.0 (ete-dashboard main 9830ee9); re-checked against Merit v11.3.1 (release pack sha256 e7f17f1e...): `tools/intake.py` IN-3.20 (commands, stop codes, the editable columns of the Mapping workbook, read from the pack's own `EDITABLE`), `lenai/mapping_assist.py`, `lenai/endo_assist.py` EA-1.0, `tools/run_menu.py` RM-1.1, `tools/dev_review.py` DR-1.0, the workflows launcher in `pack.py`, `test/catalogue_run.py` (the chain run tool by tool) |
| Script | `scripts/ud_run.py`; prints `UD-0.3 ud_run h<4 chars>` (first 4 hex characters of the file's SHA-256) |
| Runs on | Native Python on the laptop through LenAI's PowerShell tool (`py -B`), the Merit pack's pinned packages. Standard library + openpyxl in the script itself. No network, no installs |
| Writes | Only the draft folder `<client folder>_DRAFT` that `setup` makes (marker `02_Inputs\Draft_run\DRAFT_RUN.json`); every other command refuses a folder without the marker |
| Data | The skill holds no client data. The run's files stay in the draft folder; the Run Digest carries no names or figures |
| Companion | `merit-preintake-profile`: if its reference exists in the client folder it is copied with it and used as evidence for the Files tab |

## How Merit's own safeguards are kept
| Safeguard in Merit | In a draft run |
| --- | --- |
| A person confirms the Mapping workbook | Replaced by the model's judgement, logged cell by cell in `decisions.csv` with a basis; guesses listed in the report |
| Apply teaches the library | Only the draft folder's copy of the library learns; the original folder is untouched (GUARD line) |
| Stops (S- codes) | Never bypassed: a stop is fixed in the workbook, or the run ends with E-UD31 to E-UD34 |
| Data gates (quarantine limit, unreadable dates, truncated sheet, type check) | Never relaxed: the run ends with E-UD32 |
| 03b review gate | Kept by default (Development factors = INPUTS). Lifted only when the user asks for DERIVED at the start |
| Constants and dates | From the user's inputs only |

## Tested before upload (Claude's sandbox: Linux, Python 3.13, duckdb 2.0.0, pyarrow 25.0.1, openpyxl 3.1.5)
Synthetic demo client of the Merit repository (`synth/demo_portfolio.py`: one known TPA with a drifted premium
layout, one new TPA, one in-house system; 656 premium rows, 2,122 claim lines) in a client folder made from a
v10.5.0 pack build.
| # | Check | Result |
| --- | --- | --- |
| S1 | `setup` with missing and malformed inputs | E-UD01 listing all 11 problems; nothing copied |
| S2 | `setup` | Draft copy made; a second run makes `_DRAFT2` |
| S3 | `step profile`, `show` (Files, Columns with filters, Payer, `_lists`) | Profile ran in the draft; tabs printed |
| S4 | `set` with a batch holding five planted errors | E-UD10, E-UD11, E-UD12, E-UD14, E-UD17; nothing written |
| S5 | `set` with the demo client's answers (134 Files / Columns cells and date rules, then 29 Values / Endorsements cells, 7 added date-rule rows), `payer` | All written and logged (183 decisions) |
| S6 | `step values`, `step dry` before and after the answers | Stops reported line by line (17 S-ENDO, then 3 S-DATES), then "the Mapping workbook validates" |
| S7 | `step ma-extract`, `step ea-extract` | Context files written by Merit's own assists |
| S8 | `step apply`, `dev` (DERIVED) | Apply OK, 10 sources, 5 new layouts; development workbook set |
| S9 | `step workflows --bg --direct`, `status` | Preflight, premium, claims, 03b, review gate, claims second pass, rate exposure, diagnostics, headline, checks guide: all exit 0 in 22 s |
| S11 | `setup` with Sample rows 150 (and an invalid value) | Invalid value refused (E-UD01). 6 of 7 raw files cut to the header + 150 data rows (title line above a header kept; a file shorter than the sample unchanged); profile read 150 rows per sheet with the right header rows; the whole chain ran; workflows exit 1 with E-CL-MATCHRATE on one TPA (0.93, members past the cut) and the results marked SAMPLE |
| S10 | `results` | No Stop exception; premium and claims tie out; match rate 0.999 or better per TPA; headline by UW year with IBNR from the derived factors; GUARD original unchanged |

**Not tested** (no Windows or LenAI here): the launcher route (`cmd /c 05_Run_workflows.cmd nopause diag`), a
background step surviving the end of a LenAI PowerShell command, long steps on a large client, and the model's own
judgement (the test fed the demo client's answer key through `set`).

## First-run tests in LenAI (use a small or synthetic client first; record the Run Digest)
| # | Test | Pass when |
| --- | --- | --- |
| T1 | `/merit-draft-run` with the inputs of section 2 | It asks at most once (only for missing required inputs) and never afterwards |
| T2 | Setup | `ud_run.py` runs from the skill's scripts folder; WORK is `<client>_DRAFT`; the original folder has no new or changed file at the end (GUARD line) |
| T3 | Edits | Every cell it filled is in `decisions.csv` with a basis and a reason; no .xlsx was edited any other way |
| T4 | Assists | `ma_proposals_*.json` and `ea_proposals_*.json` were accepted by the assists' own apply |
| T5 | Dry run loop | It ends in "validates" within 8 rounds, or in an E-UD code with the report written |
| T6 | Background steps | `step ... --bg` returns at once and `status` reaches FINISHED; if not, it fell back to the foreground and wrote a NEWLIM line |
| T7 | Workflows | The launcher route ran (or `--direct` with a NOTE line); `results` shows the checks |
| T8 | Report | `DRAFT_RUN_REPORT.md` opens with the UNREVIEWED DRAFT line and lists every guess; the Run Digest has no names or figures |

## Re-check against Merit v11.3.1 (27 Nov 2026, Claude's sandbox: Linux, Python 3.14, the v11.3.1 release pack)
The synthetic demo client in a client folder unpacked from `Merit_v11.3.1_2026-11-26.zip`; the script unchanged but
its version line. Every Merit command it calls ran:
| # | Check | Result |
| --- | --- | --- |
| V1 | `setup` with five inputs given, three malformed | E-UD01 listing 11 problems; nothing copied |
| V2 | `setup`, `step profile`, `show Files`, `show _lists` | Draft made (2,154 files); profile ran; 10 sheets listed; the field lists are the v11 numbered labels (FW-1) |
| V3 | `set` with five planted errors | E-UD10, E-UD11, E-UD12 (the Files tab's editable columns now include Delivery, As at, OS in this file), E-UD17, E-UD13; nothing written |
| V4 | `set` (3 Files cells), `payer` (11 Payer cells), the demo answer key, `step values`, `step dry` twice | Logged; "the Mapping workbook validates" |
| V5 | `step ma-extract`, `step ea-extract`, `step apply`, `dev` (DERIVED) | All exit 0; apply OK, 10 sources, 5 new layouts |
| V6 | `step workflows --direct` | Preflight, premium, claims, 03b, review gate, claims second pass, rate exposure, diagnostics, headline, checks guide: all exit 0 (25 s) |
| V7 | `results` | GUARD original unchanged; no stop; FanDiff 0, claims tie-out 0, match rate 0.9991 or better per TPA |
| V8 | Stop codes | Intake v11.3.1 can stop with 8 codes the table did not name (S-CL-TWOEXTRACTS, S-PREM-TWOEXTRACTS, S-CL-RESTATED, S-EXCEPTION-NULL, S-EXCEPTION-DROPPED, S-SCOPE-RULE / -GRAIN / -NOWINDOW): added to section 6 |
Still not tested: the launcher route on Windows, a background step in LenAI, a large client, the model's judgement.

## Change log
- 0.3.0 / UD-0.3 (27 Nov 2026): re-checked against Merit v11.3.1 (above). Section 6 names the 8 newer stops; P2
  names the Files tab's Delivery / As at / OS in this file; R3 names Merit_CONTROLS.xlsx; the report lists the
  known text-key faults of TPA_RULES 159 as limitations. No change to the script's logic.
- 0.2.0 / UD-0.2 (15 Nov 2026): Sample rows (default 10,000 data rows per sheet, 0 = every row): setup cuts the
  draft copy's raw files (.xlsx every sheet, .csv, .parquet) to the detected header + N rows; results, report and
  digest say the figures are on the sample. Owner's request: speed.
- 0.1.0 / UD-0.1 (15 Nov 2026): first build.
