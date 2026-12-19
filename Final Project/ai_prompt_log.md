Tool: Claude (Anthropic). All AI use was allowed for this project. Below is a summary of what I asked and what I did with the answers.

| What I asked | What I did with the answer |
|---|---|
| How to inspect the Steam dataset and determine whether it contained complete data for 2025. | Ran checks in my notebook and confirmed that 24,973 games were released in 2025. |
| How to structure the dataset and filter it down to games released in 2025. | Used pandas to filter the original dataset and organize the columns needed for the analysis. |
| Help debugging the parquet import, including the pyarrow error and incorrect column names. | Installed pyarrow, corrected the lowercase column references, and successfully created steam_2025.csv. |
| How to convert estimated owner ranges into usable numerical values for ranking games. | Created separate numerical columns for the lower and upper ends of the owner estimates. |
| How to handle games with similar estimated owner counts when selecting the top 100. | Developed a consistent ranking method using estimated owners and review data to distinguish games with similar values. |
| How to process the genre column when individual games could have multiple genres. | Used pandas to split and expand the genre entries so each genre could be counted independently. |
| How to visualize genre popularity and compare the top 100 games against all 2025 releases. | Developed charts comparing genre frequencies and percentages to make differences between the two groups easier to interpret. |
| How to determine whether Action was disproportionately represented in the top 100. | Implemented a binomial test using the overall Action genre percentage as the baseline for comparison. |
| How to debug and test alternative ranking methods to make sure the results were not dependent on one particular approach. | Ran four different ranking variations and compared their results. |