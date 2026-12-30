# Logistics and Ride-Hailing Operations Analysis

**Prepared by:** Muhammad Rofiat

Eight management questions about riders, drivers, revenue and cancellations, answered with SQL.

## The problem

A mid-sized ride-hailing company in North America wanted to review its operations from June 2021 to December 2024. Are customers staying? Is revenue growing? Where are rides being cancelled, and which drivers deserve a bonus?

## Key insights

- **Riders are loyal.** Six in ten of those who joined in 2021 were still riding three years later.
- **Almost one ride in five is cancelled (18.3%).** Every city falls between about 18% and 19%, so this is a company-wide problem and not a Chicago problem.
- **Revenue is flat.** It slipped from about $415,000 in 2022 to $399,000 in 2024.
- **The bonus rules are very strict.** Only 2 of 2,000 drivers have 30 paid rides, a rating of 4.5 and fewer than 5% cancellations.

![Query and answer for Question 5.](5_Results/Query_Screenshots/5_Cancellation_Rate_by_City.png)

## Recommendations

- Treat cancellations as a company-wide priority, and record who cancelled and why.
- Review the bonus rules. If two drivers qualify, the scheme will not motivate many people.
- Next, check whether long waiting times before pickup lead to cancellations.

## Full report

[Read the PDF](Ride_Hailing_Report.pdf) or [open the Word version](Ride_Hailing_Report.docx).

## What is in this folder

- `1_Business_Question`: the question the project answers
- `2_Raw_Data`: the original data, unchanged
- `4_Analysis`: code, queries and calculations
- `5_Results`: dashboards, charts and other outputs
