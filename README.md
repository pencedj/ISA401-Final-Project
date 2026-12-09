# [What Factors Lead to Winning in the NFL?]

ISA 401 Final Project, Fall 2026, Team [9], Section [B] (Nolan Just is Section A)

<!--


## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [[https://public.tableau.com/app/profile/dylan.pence/viz/FinalGroupWorkWithStoryboard/WhatDrivesWinningintheNFL](https://public.tableau.com/app/profile/dylan.pence/viz/FinalGroupWorkWithStoryboard/WhatDrivesWinningintheNFL?publish=yes)] |
| Recorded technical presentation (YouTube, unlisted) | [https://youtu.be/rUDqbaGrzDw] |
| This repository | [https://github.com/pencedj/ISA401-Final-Project] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| [Dylan Pence] | [Cleaned the data from the web scrapes and R Packages into neat and tidy data as well as consolidated all data into one spreadshee, made visuals 5 and 6, organized the storyboard from a draft on slides, recorded technical presentation] | [https://pencedj.github.io/portfolio/] |
| [Greyson Nicholl] | [Used nflverse r package to get data on home vs away game advantage and offensive/deffensive efficency effecting win percentage. Also made made and analyzed visual 1] | [https://greysonnicholl.github.io/portfolio/ ] |
| [Nolan Just] | [Used R to analyze indoor vs outdoor performance , turnover differential, offensive/defensive effieciency, and which defensive position group is most associated with winning. Created defensive efficiency metrics and visuals in Tableau, helped organize all workbooks in into one master workbook, and helped create the final presentation. ] | [https://nolanjust1.github.io/nolanportfolio/ ] |
| [Chase Fuller] | [Obtained data by scraping data from overthecap.com regarding QB salaries and obtaining the csv file for the data on the NFL Savant page. Created and analyzed data visual 2 which covers how much a team pays their QB contributes to winning by using cleaned scraped data. Also helped write the readme file. ] | [https://github.com/pencedj/ISA401-Final-Project.git ] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

[What Really Drives Winning in the NFL?]

[This is the question every NFL team's management wants to know. While we haven't found a silver bullet, we have analyzed a few factors including indoor vs outdoor advantages, home vs away games, how much teams pay their QB, and which defensive position group has the most impact on winning. Together, these findings have helped us put together a few conclusions that would be valuable to an NFL team manager that could help them to make sure their teams know what makes a winning team.]

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| [NFL Savant] | [[url](https://www.nflsavant.com/explore?q=eyJncm91cEJ5IjoicGFzc2VyIiwibWV0cmljcyI6WyJwbGF5cyIsInBsYXlfcGN0IiwicGFzc195ZHMiLCJ0ZHMiLCJlcGFfcGxheSIsImNwb2UiLCJ5YXJkcyIsInBhc3NfdGRzIiwieXBwIl0sImZpbHRlcnMiOlt7ImlkIjoxLCJmaWVsZCI6InFiX2Ryb3BiYWNrIiwib3AiOiJpcyIsInZhbHVlIjp0cnVlfSx7ImlkIjoyLCJmaWVsZCI6InNlYXNvbiIsIm9wIjoiPSIsInZhbHVlIjoyMDI2fV0sImhhdmluZyI6eyJtZXRyaWMiOiJwbGF5cyIsIm9wIjoiPj0iLCJ2YWx1ZSI6MTAwfSwic29ydCI6eyJpZCI6ImVwYV9wbGF5IiwiZGlyIjoiZGVzYyJ9LCJsaW1pdCI6NTB9)] | [web scraping] | [one listing on one date] | `markdowns/01_acquire.Rmd` |
| [Over The Cap] | [[url](https://overthecap.com/position/quarterback/2025)] | [Dowloaded CSV file ] | [ ] | [ ] |
| [nflverse] | [N/A] | [Install R Package ] | [ ] | [ ] |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd/Web Scraping (NFL Savant).Rmd` | [Shows where/how we acquired our data] |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | [Cleans the data into several excel sheets based off the information we gathered and checks for duplicate entries] |
| 3. Merge | `markdowns/03_merge.Rmd` | [Puts all info from all the Excel sheets into 3 workbooks depending on the category it has. Also examined mismatches through merging] |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | [Made sure there wer eno data continuity errors and then combined 3 workbooks into one for analysis on Tableau] |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.6.1]. Packages: [Listed in the acquire Rmd].
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `N/A
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/[FINAL_NFL_Processed_Data].csv`
- One row is: [One team's QB stats and money allocated for the season with respect to the starter, One Team's Performance from one NFL Season, and One Team's record in a given season as well as their home and away records]


## Data Issues and How We Handled Them

We had to adjust some mismatched info for players that were traded/released midseason such as
Daniel Jones and Baker Mayfield. We had to re-match their salaires from their old teams
to their new teams for data continuity among sources.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

N/A, we passed validations

## Limitations

[We had to make our own calculations/assumptions for defensive metrics by position group.
Also, since we're using data for simplicity from 2021-2026, the data isn't exactly the best
for a thorough statsistical analysis]
