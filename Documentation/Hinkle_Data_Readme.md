# **County Education and Mental Health Analysis**

## **Project Overview**

This project looks at whether U.S. counties with higher levels of education have different rates of frequent mental distress.

## **Data Sources**

The education data come from the American Community Survey (ACS) 2018-2022 estimates, downloaded from [NHGIS](https://www.nhgis.org/). The mental health data come from the CDC PLACES 2024 county dataset on [HealthData.gov](https://healthdata.gov/CDC/PLACES-County-Data-GIS-Friendly-Format-2024-releas/55re-k4im).

## **Data Preparation**

The education data includes the percentage of adults age 25 and older with a bachelor’s degree or higher, which was calculated using education counts. The mental health data includes MHLTH\_AdjPrev, which is the age-adjusted percentage of people experiencing frequent mental distress.

The datasets are joined using county FIPS codes with a left outer join. This keeps all education records and adds matching mental health data where available. The merged data will be checked for missing values, unmatched counties, and duplicates.

## **Storage and Analysis**

The raw data and processed data are stored separately. Project files are kept in the Documentation folder of the GitHub repository. The analysis will use descriptive statistics and charts to explore the relationship between education and mental health, and the results could show a correlation for education being associated with changes in mental health.

