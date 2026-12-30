# Missing Context Dataset Analysis

**Prepared by:** Muhammad Rofiat

Five unnamed measurements, what they most likely show, and an honest statement of how sure I am.

## The problem

I was given a table of numbers with no names, units or explanation, and asked to say what it might represent. This happens in real work too, when a file arrives without notes and a decision is still needed.

## Key insights

- **March 2020: a sudden break.** Var1 fell from a daily average of about 99 to about 20. Var5 rose from about 30 to 46.
- **May 2021: recovery.** Every measurement returned to its earlier level. Var1 averaged about 97 afterwards.
- **August 2019: a false alarm.** The dip looked unusual at first, but August 2018 looks almost the same. It is part of the yearly cycle.

![Var1, Var3 and Var5 over time, with the break in March 2020.](5_Results/Trend_and_Break_Chart.png)

## Recommendations

- Ask the data owner one question: what unit is Var5 measured in? If it turned out to be temperature, my main explanation would fail.
- Treat the explanation as a working idea until the owner confirms it.

## Full report

[Read the PDF](Mystery_Dataset_Report.pdf) or [open the Word version](Mystery_Dataset_Report.docx).

## What is in this folder

- `1_Business_Question`: the question the project answers
- `2_Raw_Data`: the original data, unchanged
- `4_Analysis`: code, queries and calculations
- `5_Results`: dashboards, charts and other outputs
