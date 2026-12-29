# Analyser QC retest protocol

Shwetsar Quality Control Lab (fictional). Version 2, July 2026.

## 1. Purpose

Every village centre has a milk analyser. It measures fat % and SNF % for each farmer's pour, and the farmer is paid on those two numbers. The lab retests a random sample of pours to check that each analyser agrees with the lab.

## 2. Sampling

- Each week the lab picks **12 pours per centre** at random: different days, both shifts, any member.
- The centre secretary keeps 50 mL of that pour in a sealed, labelled bottle with an ice pack. It travels to the lab on the next milk vehicle.
- `member_ref` is a coded reference. The lab never sees farmer names.

## 3. Lab method

Fat is tested by the Gerber method and SNF by the lactometer method. **The lab result is the reference value.**

## 4. When a retest counts (validity)

A retest is valid only if **both** of these are true:

1. The lab tested it within **24 hours** of collection (`tested_at` minus `collected_at` is 24 hours or less).
2. The sample was **8.0 °C or colder** when it reached the lab (`sample_temp_c`).

## 5. Daily control check of the lab

At the start of each working day, every technician tests a control milk with certified values: **fat 4.00 %, SNF 8.50 %** (`lab_control_samples.csv`).

- If a technician's control **fat** result is outside **4.00 ± 0.05**, all **fat** results by that technician on that test date are invalid.
- If a technician's control **SNF** result is outside **8.50 ± 0.08**, all **SNF** results by that technician on that test date are invalid.
- A failed fat control does not cancel that day's SNF results, and a failed SNF control does not cancel fat results.

Match on the date in `tested_at` and the `lab_tech` column.

## 6. Typing errors

Lab results are typed in from a paper register. A fat or SNF value above 15 is impossible and is a typing error. Remove it or correct it, and record which you did and how many rows.

## 7. Difference

**Difference = centre reading - lab reading.**

A negative difference means the analyser read lower than the lab, so the farmer was paid **less** than they should have been.

## 8. Acceptance limits

| Measure | Mean difference (bias) | Spread |
| --- | --- | --- |
| Fat | within ±0.10 | at least 95% of differences within ±0.30 |
| SNF | within ±0.15 | at least 95% of differences within ±0.40 |

Report the mean difference with its **95% confidence interval** (mean ± 1.96 x SD / √n) and the **limits of agreement** (mean ± 1.96 x SD).

## 9. Status

| Status | Rule |
| --- | --- |
| PASS | Meets every fat and SNF limit in the **last 4 weeks (2 to 29 Nov 2026)** and in each calendar month August, September and October. |
| WATCH | Meets every limit in the last 4 weeks but failed at least one limit in August, September or October. |
| FAIL | Fails any limit in the last 4 weeks. |

Periods use the `collected_at` date.

## 10. Money impact

- Payment for a pour = kg x (fat % / 100 x fat rate + SNF % / 100 x SNF rate), where kg = litres x 1.030.
- Rates change every 10-day cycle (`payment_cycles.csv`).
- The money effect of a reading error is: kg x (fat error / 100 x fat rate + SNF error / 100 x SNF rate).
- Estimate the impact only for faults that break the limits, only for the milk the fault affected and only for the period it lasted.
- Sign: **positive = farmers were overpaid, negative = farmers were underpaid.**
