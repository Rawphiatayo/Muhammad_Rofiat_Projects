# Outlier Detection in Kwara State Election Data

**Prepared by:** Muhammad Rofiat

A map-based check that compares each polling unit with its neighbours to find results worth reviewing.

## The problem

After the election there were many claims of irregular results. Checking every polling unit by hand is not realistic. This project asks a simpler question: where should reviewers look first?

## Key insights

- **Open Space Ode Opele is the strongest case.** It recorded 72 NNPP votes, while none of its 70 neighbours recorded more than 2.
- **The other three are weaker evidence.** Each has only two neighbours, which makes its score look more extreme than it is.
- **A list of 2,367 places becomes a short, ranked list** for each party.

![NNPP map. Red markers are the three highest scores.](5_Results/Maps/NNPP_Top3_Outliers_Map.png)

## Recommendations

- Compare the original result sheets with the recorded figures for the highest-ranked units, starting with Open Space Ode Opele.
- Next, require at least five neighbours before giving a score, and correct the locations that were placed wrongly.

## Full report

[Read the PDF](Election_Outlier_Report.pdf) or [open the Word version](Election_Outlier_Report.docx).

## What is in this folder

- `1_Business_Question`: the question the project answers
- `2_Raw_Data`: the original data, unchanged
- `3_Cleaned_Data`: the data after cleaning
- `4_Analysis`: code, queries and calculations
- `5_Results`: dashboards, charts and other outputs
