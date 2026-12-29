# Task 3: Milk Analyser Accuracy Audit

> \*\*For your certificate you only need the steps in START-HERE.md.\*\* This file describes the full version. It is optional.

**Field:** Data Analytics | **Level:** Applied | **Time:** about 18 hours
**Organisation:** Shwetsar Milk Producers' Cooperative Union (fictional)

\---

## The situation

Every Shwetsar village centre has a milk analyser. When a farmer pours milk, the analyser measures its fat % and SNF % (solids-not-fat), and the farmer is paid on those two numbers. A reading that is 0.2 too low on fat costs the farmer about 60 paise on every litre. Over a few months, for a whole village, that adds up to lakhs of rupees.

To keep the analysers honest, the plant's quality lab retests 12 random pours from every centre every week. Members have also complained about readings at a few centres.

The Quality Head wants an **analyser audit** before the next board meeting:

* Which analysers disagree with the lab, by how much, and since when?
* How much money did farmers gain or lose because of it?
* Which member complaints are backed by the data, and which are not?

You are the analyst. Your audit will decide which analysers are recalibrated, whether any farmers are compensated, and how the cooperative replies to members.

## What you will produce

1. An **analyser scorecard**: one row per analyser (14 rows).
2. **Charts**: a weekly chart for every analyser you do not mark PASS, with the relevant service-log dates marked.
3. A **payment impact table**: rupees gained or lost by farmers for each fault.
4. A **findings note** (2 pages or fewer) for the Quality Head, with a reply to each member complaint.

## What is in this kit

|File|What it is|
|-|-|
|`qc\_retests\_aug\_nov2026.csv`|2,856 lab retests, 3 Aug to 29 Nov 2026. Columns: `sample\_id`, `centre\_code`, `analyser\_id`, `member\_ref` (coded, no names), `species` (cow or buffalo), `shift` (M or E), `collected\_at`, `litres`, `centre\_fat`, `centre\_snf` (what the centre analyser read), `lab\_received\_at`, `sample\_temp\_c` (on arrival at the lab), `tested\_at`, `lab\_tech`, `lab\_fat`, `lab\_snf` (the lab's reference values).|
|`lab\_control\_samples.csv`|Each technician's daily test of a control milk with certified values fat 4.00 and SNF 8.50. Columns: `test\_date`, `technician`, `control\_lot`, `certified\_fat`, `certified\_snf`, `measured\_fat`, `measured\_snf`.|
|`analysers.csv`|The 14 analysers: ID, centre, model, install date and firmware version on 1 August.|
|`analyser\_service\_log.csv`|Every calibration, repair and update from August to November: `date`, `analyser\_id`, `action`, `done\_by`, `note`.|
|`centre\_daily\_volumes.csv`|6,664 rows: litres per centre, day, shift and species, with the average fat % and SNF % **as recorded by that centre's analyser**. Use it for money impact.|
|`payment\_cycles.csv`|Fat and SNF rates (₹ per kg) for each 10-day payment cycle.|
|`qc\_protocol.md`|The lab's rules: which retests count, the daily control check, acceptance limits, status labels and the money formula. **Read this first.**|
|`member\_feedback\_log.md`|Five member complaints from August to November.|
|`scorecard\_template.csv`|The exact columns for your scorecard, one row per analyser.|
|`impact\_template.csv`|The exact columns for your payment impact table.|

## Tools

Python with pandas and matplotlib in Jupyter or Google Colab is the easiest route. A spreadsheet (Google Sheets or LibreOffice Calc) also works if you are comfortable with lookups and pivot tables. Everything is free.

## Steps

1. **Read the protocol and the feedback log.** List every rule you will need to apply and every claim you will need to test.
2. **Decide which retests count.** Apply the validity rules, the daily control rule (fat and SNF separately) and the typing-error rule. Build a small exclusions table: the reason, how many fat results and how many SNF results it removed.
3. **Compute the differences.** Difference = centre reading minus lab reading. Do this for fat and for SNF.
4. **Score each analyser.** For the last 4 weeks (2 to 29 Nov) and for each month from August to October, work out the bias, its 95% confidence interval, the limits of agreement and the share of differences inside the spread limit. Give each analyser a status using the protocol.
5. **Investigate every analyser that is not PASS.** Plot its weekly mean difference (and spread, if that is the problem). Mark the service-log dates on the chart. Split by species and by shift where it could matter. Find when the problem started and, if it ended, when it ended.
6. **Check the reference too.** The lab can also be wrong. Look at each technician's control results over time and make sure your conclusions do not depend on a bad lab day.
7. **Put a rupee value on each fault.** Use `centre\_daily\_volumes.csv` and `payment\_cycles.csv` with the money formula in the protocol. Only count the milk and the period each fault affected. Say who gained and who lost. As a cross-check, see whether the daily averages in `centre\_daily\_volumes.csv` move at the same dates.
8. **Answer each complaint.** For FB-01 to FB-05, say: supported, not supported, or explained by something else. Back each verdict with at least one number.
9. **Write the findings note.** Start with the answer. Then the scorecard summary, the money, the complaint replies and the actions you recommend, with who should do each one.

## Deliverables

Put everything behind **one public link**.

**Option A (preferred): public GitHub repository** containing:

* `scorecard.csv` (template columns, 14 rows)
* `impact.csv` (template columns, one row per fault)
* `exclusions.csv` or a table in your README
* a `charts/` folder with PNG charts
* your notebook or scripts, and a `README.md` saying how to run them
* `findings\_note.pdf` or `findings\_note.md`

**Option B: Google Drive folder (Anyone with the link can view)** containing a Google Sheet (tabs: `Scorecard`, `Impact`, `Exclusions`, `Working`), the chart images and the findings note as a Google Doc or PDF.

## Also part of this project: Warn earlier next time

Write a simple weekly rule that would have warned the dairy about each faulty analyser. Apply it to all weeks, and count how many weeks earlier it warns and how many false alarms it gives.

* **Hand in:** early\_warning.csv (analyser, week of the warning, week of your finding) and the rule in one sentence in the findings note
* **Your reviewer checks:** The rule uses only data that was known in that week, and the note gives its false alarms.

## How to submit

1. Open your link in a private (incognito) window. It must open without signing in.
2. Paste the link into the Task 3 box on your Torodo dashboard and submit.
3. A person reviews every submission within 24 hours. If something needs fixing, you will see the reviewer's note on your dashboard and can resubmit.

## Acceptance criteria

The reviewer will check that:

1. The link opens without sign-in and contains the scorecard, impact table, charts and findings note.
2. The scorecard uses the template columns, has 14 rows and is built only from valid retests. Your exclusion counts are shown by reason.
3. The analysers you mark FAIL or WATCH match the reviewer's key, and your last-4-week bias figures are within ±0.03 of the key.
4. Every analyser not marked PASS has a weekly chart with the relevant service-log dates marked on it.
5. The impact table gives the measure, species, period, direction and a rupee amount for each fault. Amounts are within ±15% of the reviewer's figures.
6. Each of the five complaints gets a clear verdict backed by at least one number.
7. The findings note is 2 pages or fewer, starts with the answer and ends with actions and who should take them.

## Self-check before you submit

* Did you apply the daily control rule to fat and SNF separately, matched on the test date and the technician?
* Would any analyser change status if you had not checked the lab's own control results? If so, did you say so in your note?
* For each fault, did you check whether it affects both species and both shifts, or only some of the milk?
* Is the sign of every rupee amount right? Negative means farmers were underpaid.
* Did you look for problems nobody complained about?
* Could the Quality Head act on your note without opening your notebook?

## Data notice

All data is synthetic and created for Torodo. Shwetsar, its centres, analysers, lab staff and members are fictional. Gerber and lactometer are general lab methods named for realism only. Nothing here is advice on real dairy testing or payments.


\## Google Sheets Analysis



\*\*Workbook:\*\* Task 3: Milk Analyser Accuracy Audit
## Google Sheets Analysis

**Workbook:** Task 3: Milk Analyser Accuracy Audit

[Open the complete analysis workbook](https://docs.google.com/spreadsheets/d/e/2PACX-1vTGBMyfJqoyTMjs7ijoi_ztzgb3cgH2eRA0QiVU9WiMcs-UWZ4GFmR4GuIeujMhWWPBQCncnC2lMM42/pub?output=ods)