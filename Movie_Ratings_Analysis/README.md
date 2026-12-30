# Movie Ratings Analysis

**Prepared by:** Muhammad Rofiat

How people rate movies, and what that means for a service that suggests what to watch next.

## The problem

Streaming services depend on good suggestions. Before anyone builds a recommendation system, it helps to know how people actually rate movies, and where the data could mislead the system.

## Key insights

- **People are generous.** 81% of ratings are 3 stars or higher, and the average is 3.5 out of 5.
- **A small group dominates.** The most active 10% of people gave 48% of all ratings.
- **Genre matters.** Film noir (3.9) and war movies (3.8) have the highest average ratings. Horror has the lowest (3.3).
- **A few films attract the most ratings.** Forrest Gump (329), The Shawshank Redemption (317) and Pulp Fiction (307) lead.

![Movie ratings distribution.](5_Results/Charts/Distribution%20of%20ratings.png)

## Recommendations

- Compare each rating with that person's own average, so generous and strict raters are treated fairly.
- Suggest popular, well-rated movies to new users until the system knows their taste.
- Next, build a simple recommender and test it on people it has not seen before.

## Full report

[Read the PDF](Movie_Ratings_Report.pdf) or [open the Word version](Movie_Ratings_Report.docx).

## What is in this folder

- `1_Business_Question`: the question the project answers
- `2_Raw_Data`: the original data, unchanged
- `3_Cleaned_Data`: the data after cleaning
- `4_Analysis`: code, queries and calculations
- `5_Results`: dashboards, charts and other outputs
