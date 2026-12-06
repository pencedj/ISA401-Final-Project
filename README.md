# [Project Title]

ISA 401 Final Project, Fall 2026, Team [9], Section [B]

<!--
How to use this template (delete this comment block once your team is set up):

1. One teammate clicks "Use this template" > "Create a new repository" on GitHub.
   Owner: that teammate. Name: something descriptive (for example, ohio-housing-affordability).
   Visibility: Public.
2. That teammate opens Settings > Collaborators and adds every other team member.
3. Every team member clones the new repository in GitHub Desktop (File > Clone repository)
   to M:\isa401\ and opens project.Rproj in RStudio.
4. Replace every [bracketed] placeholder below. Keep the headings: they follow the
   Project page on Canvas, and this README is the index of your final submission.

Never commit API keys. Keep them in a .Renviron file in this folder (already in .gitignore).
-->

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [link] |
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | [link] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| [Dylan Pence] | [Cleaned the data from the web scrapes and R Packages into neat and tidy data as well as consolidated all data into one spreadshee, made visuals 5 and 6, organized the storyboard from a draft on slides, recorded technical presentation] | [https://USERNAME.github.io/portfolio/#...] |
| [Greyson Nicholl] | [Used nflverse r package to get data on home vs away game advantage and offensive/deffensive efficency effecting win percentage. Also made made and analyzed visual 1] | [ ] |
| [Nolan Just] | [Used R to analyze indoor vs outdoor performance , turnover differential, offensive/defensive effieciency, and which defensive position group is most associated with winning. Created defensive efficiency metrics and visuals in Tableau, helped organize all workbooks in into one master workbook, and helped create the final presentation. ] | [ ] |
| [Chase Fuller] | [Obtained data by scraping data from overthecap.com regarding QB salaries and obtaining the csv file for the data on the NFL Savant page. Created and analyzed data visual 2 which covers how much a team pays their QB contributes to winning by using cleaned scraped data. Also helped write the readme file. ] | [ ] |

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
| 1. Acquire | `markdowns/01_acquire.Rmd` | [ ] |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | [ ] |
| 3. Merge | `markdowns/03_merge.Rmd` | [ ] |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | [ ] |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.x.x]. Packages: [list them, or point to the setup chunk that installs them].
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `[KEY_NAME]=`
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/[name].csv`
- One row is: [ ]
- Rows and columns: [ ]

| Column | Type | Description | Source |
|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] |

## Data Issues and How We Handled Them

[Missing values, inconsistent formats, duplicate records, mismatched keys: what you found and what you did.]

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| [ ] | [ ] | [ ] |

## Limitations

[Assumptions, gaps in the data, and what the dataset cannot answer.]
