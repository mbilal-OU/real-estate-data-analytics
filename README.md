# Real Estate Data Analytics

### Exploratory Analysis of King County Housing Sales

## Project Overview

This project explores residential real estate data from King County, Washington, using Python. The objective is to understand how property characteristics relate to housing prices and examine changes in monthly sales activity.

The analysis uses descriptive statistics and data visualization to investigate patterns in the housing market. It focuses on interpreting the data rather than building predictive models.

**GitHub Repository:** https://github.com/mbilal-OU/real-estate-data-analytics

## Academic Context

This project was completed as part of **MIS 5470: Practical Computing for Data Analytics**, taught by **Professor Mark Isken** at **Oakland University**, during Fall 2026.

The course contributes to my ongoing **Graduate Certificate in Data Science**, which I am pursuing alongside my PhD in Biological and Biomedical Sciences.

The project provides practical experience with Python programming, data exploration, statistical summaries, data visualization, and Git-based version control.

## Dataset

The analysis uses the **King County House Sales** dataset, containing 21,613 house-sale records and 21 original variables.

The dataset includes information about:

- Sale prices and transaction dates
- Bedrooms, bathrooms, and living area
- Property condition and construction grade
- Lot size, construction year, and renovations
- Geographic location and waterfront status

**Data Source:** [King County House Sales : GeoDa Data and Lab](https://geodacenter.github.io/data-and-lab/KingCounty-HouseSales2015/)

The original dataset is stored locally in `data/kc_house_data_original.csv` and excluded from Git version control.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and programming |
| Pandas | Data loading, exploration, and aggregation |
| Matplotlib | Data visualization |
| Seaborn | Statistical graphics |
| Jupyter Notebook | Interactive analysis and documentation |
| Git and GitHub | Version control and project management |

## Exploratory Data Analysis

The project begins with an examination of the dataset structure, variable types, missing values, and descriptive statistics.

Four visualizations are then used to explore different aspects of the housing market.

### 1. Housing Prices and Living Area

A scatter plot examines the relationship between interior living area and sale price, with construction grade represented by color.

### 2. Price Distributions by Bedroom Count

Faceted histograms compare house-price distributions across properties with two, three, four, and five bedrooms.

To improve readability, the histograms display properties priced at $2 million or below. This excludes 179 of the 21,067 selected observations (0.85%) from this visualization only.

### 3. Monthly Housing Sales Trends

A time-series plot displays the number of housing transactions per month from May 2014 through May 2015.

### 4. Property Condition and Housing Prices

Boxplots compare house-price distributions across property-condition ratings, highlighting differences in median prices, variability, and extreme observations.

## Key Findings

- **Property size:** Larger homes generally sell for higher prices, although considerable price variation exists among similarly sized properties.
- **Construction grade:** Higher-grade properties are more frequently associated with higher sale prices.
- **Price distributions:** House prices are right-skewed across the selected bedroom categories, with relatively few exceptionally expensive properties.
- **Sales activity:** Monthly sales declined toward January 2015 and increased again through April 2015.
- **Property condition:** Homes rated condition 5 have the highest median sale price ($526,000). However, median prices do not increase consistently across all condition ratings.

## Limitations

This is an exploratory analysis, so the observed relationships should not be interpreted as causal.

Several considerations are important:

- Extreme property prices influence the distributions and visual scales.
- Some property-condition categories contain substantially fewer observations than others.
- The time series covers approximately one year, limiting conclusions about recurring seasonal patterns.
- The first and last months have incomplete date coverage.
- The faceted histograms focus on a restricted price range for visualization purposes.

## Repository Structure

```text
real-estate-data-analytics/
├── data/
│   ├── kc_house_data_original.csv
│   └── data_dict.md
├── real_estate_data_analytics.ipynb
├── real_estate_data_analytics.html
├── README.md
└── .gitignore
```

The `data/` directory is maintained locally and excluded from the public GitHub repository.

The HTML report is generated from the completed Jupyter notebook.

## Running the Analysis

1. Clone or download this repository.
2. Download the King County House Sales dataset from the source linked above.
3. Create a `data/` folder and place the dataset in it with the filename `kc_house_data_original.csv`.
4. Ensure Python, Pandas, Matplotlib, Seaborn, and Jupyter are installed.
5. Open `real_estate_data_analytics.ipynb` in Jupyter Notebook or VS Code.
6. Run the notebook cells in order to reproduce the analysis and visualizations.

The exported HTML report can be viewed without executing Python code.

## Course and Learning Resources

- [MIS 5470 : Practical Computing for Data Analytics](https://pcda.misken.org/)
- [Professor Mark Isken : Oakland University](https://www.oakland.edu/business/faculty-staff-directory/mark-isken/)
- [Exploratory Data Analysis with Python : Course Module](https://pcda.misken.org/modules/10_eda_python)
- [Git and GitHub : Course Module](https://pcda.misken.org/modules/git_intro)
- [King County House Sales Dataset : GeoDa](https://geodacenter.github.io/data-and-lab/KingCounty-HouseSales2015/)

## Author

**Muhammad Bilal**

PhD Student, Biological and Biomedical Sciences  
Graduate Certificate in Data Science (in progress)  
Oakland University, Rochester, Michigan

**GitHub:** https://github.com/mbilal-OU

---

*Developed as part of academic coursework and maintained as a Python data analytics learning and portfolio project.*