# UAE layer: worked check on a filed eForm (CBUAE eForms v1.7)

Layer file 14, added 26 Nov 2026. The rules below were re-derived from a real, completed filing for the quarter ending 30 Sep 2026. The figures are **anonymised as "Insurer U"**: a composite UAE insurer (motor-led P&C, group medical, minimal group life). Never name the company, or guess its name.

All amounts are in AED m. The eForm cover label says "000's", but the cells hold full AED, and minimums are entered as 3,000,000 etc.

Use this file to: sanity-check any UAE SCR or MGF build against a real filing; answer "how does the template actually compute X"; and run the load tests in §3.

## 1. How the template computes (verified on the filing)
1. **Catastrophe perils combine by root-sum-square, not by straight sum.**
   - Health, UAE: √(1%² + 1%² + 2%²) = **2.45%** of net written premium (not 4%).
   - Non-life, UAE: √(1%² + 1.5%² + 1%² + 0.5%²) = **2.12%** (not 4%).
   - Regions then combine by sum of squares.
2. **Underwriting aggregation:** premium and reserve risk combine per segment at 0.5, then across segments with the line correlation matrix (0.25 / 0.5). The result sits well below a premium–reserve-only combination of the totals.
3. **Operational risk (SM-5):**
   - The higher of: premium part = 5% × gross earned premium; or technical-provision part = 3% non-life + 0.5% life + 3% health, on current gross technical provisions.
   - **Growth load** = factor × max(0, current basis − 1.2 × prior-year basis), added to each part.
   - Cap at 30% × BSCR.
   - **Then add 2% × other operating expenses outside the cap.** In the filing, the 2% on other operating income was not added.
   - Calculated on gross figures, so reinsurance gives no relief.
4. **MGF (SM-6) build** = MIN of:
   - (a) the sum over lines of MAX(net earned premium × factor, minimum);
   - (b) total net earned premium × the net-earned-premium-weighted factor of the top-5 lines, with a minimum equal to the sum of the top-5 minimums.
   - Then MGF = MAX(result, SCR / 3).
   - Net earned premium = net written premium (12 months) + opening UPR − closing UPR.
5. **Subordinated liabilities** count toward BOF only up to (MCR − net admissible assets); the excess becomes AOF.
6. **Interest rate risk** is the fall in net asset value under shocked asset and liability cash-flow buckets. It is not a factor.
7. **eForms v1.7** is the version being filed for 2026 quarters.

## 2. Check case: Insurer U, 30 Sep 2026 (AED m)
Inputs (gross / net, last 12 months):
- **Health (group plus PA):**
  - Gross written premium 300.9 / net 140.4 (net/gross 46.6%).
  - Gross technical provisions 180.2 / net 79.1.
  - Expected future profit 5.76.
- **Non-life:**
  - Gross written premium 517.9 / net 430.4. Motor comprehensive 219.8 / 198.3; TPL 131.1 / 131.1; commercial motor 53.8 / 53.8; commercial fire 41.0 / 17.5; other lines 72.2 / 29.7.
  - Gross technical provisions 469.9 / net 354.5.
  - Expected future profit 29.14.
- **Earned premium (gross, excluding unit-linked):** 716.8, against 548.3 the prior year.
- **Assets:**
  - Listed UAE equity 114.7.
  - Developed real estate 83.7.
  - Cash at banks 144.4.
  - Receivables: 99.4 within 3 months, 35.4 over 3 months.
  - Reinsurance recoverables 207.3, mostly rated AA–A.
- **Total net earned premium:** 486.1. Top 5 lines by net earned premium: 457.5.

Expected outputs (LenAI should reproduce them within ±0.1):
| Module | Value |
|---|---|
| Health premium & reserve 10.51; cat 3.44; lapse 2.30 → **Health UW** | **12.07** |
| Non-life premium & reserve 48.80; cat 9.13; lapse 11.66 → **Non-life UW** | **53.14** |
| Life UW | 0.03 |
| Market (equity 22.57, real estate 16.74, interest rate 15.45, concentration 6.37, currency 2.83) | **48.25** |
| Credit (receivables 46.81, of which over 3 months 31.89; reinsurers 0.28; banks 0.26) | **46.82** |
| **BSCR** | **108.08** |
| Operational: premium part 35.84 + growth 2.94 = 38.78 → cap 32.42 + 0.08 expenses | **32.50** |
| **SCR** | **140.58** |
| MGF: (a) 151.2; (b) 486.1 × 26.72% = 129.9 → MIN = 129.9; SCR/3 = 46.9 | **129.88** |
| BOF (admissible assets less liabilities; IFRS equity 128.9) | **29.76** |
| Coverage: SCR / MGF / MCR (AED 100m) | **21% / 23% / 30%** |

## 3. Load tests U1-U5 (run in a new chat after upload)
**U1.** Why is Insurer U's health premium and reserve charge almost unchanged if it retains 50% instead of 46.6%? *(The 50% floor already applies on premium.)* What happens to its MGF? *(It rises by about 26% of the extra net earned premium.)*
**U2.** What does collecting 10m of receivables older than 3 months save? *(About 7.5m of receivables charge (90% → 15%), before diversification.)*
**U3.** Which test binds once SCR falls below about 130m? *(MGF.)*
**U4.** What is the effective UAE health catastrophe rate, and why? *(2.45%, because the perils combine by root-sum-square.)*
**U5.** Why does the reinsurance panel's rating barely move Insurer U's SCR? *(PDs are 0.002–0.05% for A and above on 50% of recoverables. The charge is 0.28m on 207m of recoverables.)*
