# Wake County Food Inspection Analysis

PLAN 372 Final Project - Megan Gao

## Research Question

Do inspection scores vary by location in Wake County?

## How to Run

Open `final_report.qmd` in RStudio and click "Render" button.

Or in R:
```r
install.packages(c("tidyverse", "lubridate"))
rmarkdown::render("final_report.qmd")
```

## Data

77,000+ inspection records from Wake County Open Data Portal (2012-2024).

**Note:** Dataset lacks geographic identifiers (ZIP, coordinates), limiting spatial analysis.

## Key Findings

- Average score: 96.5/100
- 80% of restaurants score "Good" or "Excellent"
- Scores stable over time
- Modest variation across inspectors

## Files

- `final_report.qmd` - Main analysis and report
- `data/Food_Inspections.csv` - Raw data
