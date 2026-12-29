# Start here: Task 3, Milk Analyser Accuracy Audit

This is all you need for your certificate. `README.md` describes the full version. It is optional, for those who want to do more.

## Steps

1. **Open the test results.** Open qc_retests_aug_nov2026.csv in Google Sheets. Every row is one milk sample, measured at the centre and again in the lab.
2. **Calculate the difference.** Add a column: centre_fat minus lab_fat. Leave out rows where one of the two is empty.
3. **Average per machine.** Make a pivot table with the average difference and the number of samples for each analyser_id. Sort it. A good machine is close to 0.
4. **Look at the worst machine.** Take the machine that is furthest from 0. Draw a line chart of its average difference for each week. When did it start? Look in analyser_service_log.csv for that date.
5. **Write what you found.** In 5 to 8 sentences: which machines need a check, how far off they are, and if farmers were paid too much or too little.

## What you submit

- One Google Sheet with the table, the chart and your text

Write this title at the top of your work: **Task 3: Milk Analyser Accuracy Audit**

Paste one link that opens without signing in into Task 3 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- The table shows all 14 machines with the average difference.
- The chart has a title and labels on both axes.
- Your text names the machines to check, each with its number.
