# Canada Population Dashboard on Streamlit
An interactive dashboard built with Python and Streamlit to explore Canadian population trends across 10 provinces and 3 territories from 1991 to 2023.

**[Launch Dashboard](https://canada-population-dashboard.streamlit.app/)**

## Project Overview
This project explores historical population trends using quarterly population estimates from Statistics Canada. Users can filter data by location and time period, calculate population growth, and compare demographic trends across regions.

## Features
- Interactive date and location filters
- Quarterly population trend visualization
- Percentage growth calculations
- Side-by-side regional comparisons
- Expandable historical data table

## Key Findings
Between Q3 1991 and Q1 2023, Canada's population increased by approximately 12 million people.

| Location | Q3 1991 | Q1 2023 | Growth |
|---|---:|---:|---:|
| Canada | 28,037,420 | 39,566,248 | 41.12% |
| Alberta | 2,592,306 | 4,647,178 | 79.27% |
| British Columbia | 3,373,787 | 5,399,118 | 60.03% |

Alberta and British Columbia each gained approximately 2 million
residents. Alberta experienced higher relative growth due to its
smaller starting population.

## Technologies Used

| Technology | Application |
|---|---|
| Python | Application development |
| Pandas | Data manipulation and filtering |
| NumPy | Numerical data handling |
| Matplotlib | Data visualization |
| Streamlit | Interactive dashboard development |
| Streamlit Community Cloud | Application deployment |
| GitHub | Version control |

## Data Source

[Statistics Canada – Quarterly Population Estimates](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1710000901)

Historical dataset provided through
[Marco Streamlit repository](https://github.com/marcopeix/MachineLearningModelDeploymentwithStreamlit/tree/master/12_dashboard_capstone/data/quarterly_canada_population.csv).
