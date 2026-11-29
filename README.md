# malaysia-household-income-powerbi
Power BI dashboard analysing Malaysian household income by district, 2019-2024
# Malaysia Household Income Analysis by District (2019-2024)

A 4-page Power BI dashboard analysing median household income across 151 Malaysian districts, built for my Digital Economy Technology course at UTAR.

## Questions
- Which districts have the highest and lowest incomes?
- Which districts grew fastest from 2019 to 2024?
- Is the gap between the richest and poorest districts widening?
- How did incomes change through the pandemic years and the recovery?

## Key findings
- In 2024, Ulu Langat (RM 11,404) had a median household income about 4.4× that of Bukit Mabong (RM 2,589), the lowest.
- Telupid (Sabah) grew fastest at 10.2% a year; 10 of the 15 fastest-growing districts are in Sabah and Sarawak.
- 37 districts had lower income in 2022 than in 2019; only 14 fell between 2022 and 2024.
- The gap between the richest and poorest district widened from RM 6,994 (2019) to RM 10,279 (2022), then narrowed to RM 8,815 (2024).

## Dashboard pages
1. **Key Findings:** summary of the main results
2. **Overview:** income by state and year
3. **District Ranking:** top 10 and bottom 10 districts
4. **Growth & Gap:** growth rates (CAGR), income gap by year and a detail table

## What I did
- Cleaned the data in Power Query (fixed inconsistent district names, for example "Hulu" to "Hulu Terengganu")
- Handled districts with missing survey years (154 districts have data for all three years)
- Wrote DAX measures: median income, change, CAGR and income gap
- Built the dashboard with a theme, slicers, charts and a detail table

## Files
- `Malaysia_Household_Income.pbix`: the Power BI report (open with Power BI Desktop)
- `Malaysia_Household_Income.pdf`: PDF export of the dashboard
- Screenshots of each page

## Data
Department of Statistics Malaysia (OpenDOSM), Household Income by District, licensed CC BY 4.0.
Income figures are nominal (not adjusted for inflation). Survey years: 2019, 2022 and 2024.

## Limitations
- Only three survey years, so trends are based on three points per district.
- Small districts have smaller survey samples, so some changes may reflect sampling variation.
- Districts without data for all three years are excluded from the growth analysis.

## Tools
Power BI, Power Query, DAX

## Author
Thanajeyan, Digital Economy Technology, UTAR
