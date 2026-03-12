# Data-Harvesting-project

## Project Overview

This project investigates touristification, the process by which residential properties are gradually converted into short-term tourist rentals and its potential effect on rental prices across the Community of Madrid. When an area becomes increasingly popular with tourists, the demand for short-term accommodation rises. Property owners quickly notice that renting to tourists can be far more profitable: a tourist pays per night what a resident might pay per week. The consequences for local housing markets are significant. As more properties shift toward tourism, the supply available to long-term residents shrinks — and when supply falls while demand stays constant or grows, prices rise. Long-term residents, particularly younger people and low-income households, find themselves competing for a shrinking pool of homes at increasingly unaffordable prices.

The analysis focuses on both levels: the first research question is focused on the municipal level, while the second research question is focused on the zone level. These are the seven zones of the Community of Madrid:

1.  Madrid City
2.  Corredor del Henares
3.  South urban area
4.  Northwest urban area
5.  North mountain
6.  Cuenca del Alberche
7.  Cuenca del Tajuña

## Research Questions

**RQ1: Do municipalities with greater tourist pressure have a higher proportion of tourist accommodations?**

This first question asks whether areas that receive the most tourists are also the ones where more homes have been converted into short-term rentals. To measure tourist pressure, we use two different variables at the municipality level:

-   Tourists per inhabitant — sourced from Dataestur via API (foreign tourists only; see limitations).
-   Tourist accommodations per inhabitant — also sourced from Dataestur via API.

Number of inhabitants used to compute both variables were obtained by scraping the INE municipal register.

**RQ2: Do areas with a higher proportion of tourist accommodations tend to have higher average rental prices?**

This second question examines whether areas with more tourist accommodation are also more expensive for long-term renters. The key variable is:

-   Average monthly rental price per square metres — obtained through web scraping of Fotocasa.

## Data Sources

| Number of tourists \| [Dataestur](https://www.dataestur.es/apidata/) \| API \| Municipality \|
| Tourist accommodations \| [Dataestur](https://www.dataestur.es/apidata/) \| API \| Municipality \|
| Inhabitants \| [INE – Padrón Municipal](https://www.ine.es/jaxiT3/Tabla.htm?t=2881&L=0) \| Web scraping \| Municipality \|
| Rental prices (€/m²) \| [Fotocasa](https://www.fotocasa.es/) \| Web scraping \| Zone \|

## How to Reproduce the Analysis

### Step 0 - Set-up

Install all the required packages by running:

``` r
install.packages(c(
  # Data wrangling
  "tidyverse",
  "dplyr",
  "tidyr",
  "stringr",
  
  # Web scraping
  "rvest",
  "httr",
  "jsonlite",      # for Dataestur API parsing
  
  # Spatial data
  "mapSpain",
  "sf",
  
  # Visualisation
  "ggplot2",
  "ggrepel",
  
  # Statistics
  "broom",
  
  # Utilities
  "readxl",
  "writexl",
  "haven"
))
```

### Step 1 – APIS

We query the Dataestur API (managed by SEGITTUR, Spain's public tourism technology agency) to retrieve data on tourist accommodations by municipality. The base URL is common to all endpoints in this API.

Endpoint used: VIVIENDA_TURISTICA_INE_MUN_DL. This endpoint returns data on tourist housing (viviendas turísticas) at the municipality level, sourced from INE records. Parameters: - desde (año) / desde (mes): start of the time range → January 2025 - hasta (año) / hasta (mes): end of the time range → March 2026 - Provincia: filters results to the province of Madrid only. We extract the raw content returned by the API, save it locally as a CSV, and read it into R. We specify Latin1 encoding to correctly handle Spanish characters (ñ, accents, etc.).

A second request to the same API retrieves data on tourism by municipality and country of origin.

Endpoint used: TURISMO_RECEPTOR_MUN_PAIS_DL. This endpoint returns data on inbound (receptor) tourism at the municipality level, broken down by country of origin. Parameters: - desde (año) / desde (mes): start of the time range → January 2025 - hasta (año) / hasta (mes): end of the time range → March 2026 - CCAA: filters to the autonomous community of Madrid - Provincia: further filters to the province of Madrid

### Step 2 - INE web scrapping

In this part we extract the table about number of inhabitants in each municipality of the Community of Madrid from INE. We first set a user agent when connecting to the INE website, as good practice to avoid being blocked. We read the HTML from the INE page containing the municipal population register (Padrón Municipal, table t=2881), which provides the number of inhabitants per municipality in the Community of Madrid.

### Step 3 - Cleaning the dataset and answering RQ 1

The next step is cleaning the three databases (INE data, tourist arrivals data and tourist accommodation data) in order to merge them into a single table at the municipal level and construct the two variables of interest for the analysis. Based on this dataset we answered the first research question exploring the relationship between variables tourists/inhabitants and %\_tourists_accommodation with a scatter plot.

### Step 4 - Fotocasa web scrapping

The following code performs web scraping on the Fotocasa homepage to extract information about variables of rent, specifically the monthly price and square meters We have run this process for the seven different areas of Madrid listed on the Fotocasa website. First, using Selenium, we open the browser, access the website, accept cookies and dismiss pop-up windows in order to interact with the page. Next, we scroll progressively to load the available articles and extract the two variables for each. Finally, we save this data in a table, adding a column for the corresponding area.

-   The Fotocasa scraper includes delays between requests (`Sys.sleep()`) to avoid triggering rate limits. We recommend not to reduce these delays.

### Step 5 - Cleaning the dataset and answering RQ 2

In this step we clean and prepare the dataset based on Fotocasa information and the percentage of tourist accomodation, in order to answer the second research question exploring the relationship between the variables %\_tourists_accommodation and monthly price/m2 with a boxplot and scatter plot.

## Limitations

**Underestimation of tourism** The Dataestur API only provides data on foreign tourists, excluding domestic visitors. In many municipalities — primarily frequented by Spanish residents — this leads to systematic underestimation of actual tourist pressure.

**Underestimation of tourist accommodation.** Spain's regulatory legislation for short-term rentals is fragmented since non-negligible share of tourist accommodation are not officially registered. Therefore, `%_tourists_accommodation` variable likely underestimates the true scale of touristification.

**Bot-detection issue while scrapping Fotocasa** Bot-detection on Fotocasa forced us to aggregate rental price searches from the municipality level to the zone level, since running loops with the code made the website identify us directly as bots. This produces a unit of observation mismatch between RQ1 (municipality) and RQ2 (zone), limiting our ability to detect within-zone variation.

## Authors

*100453622 -\> Alicia Mira Guirao*

*100453429 -\> Eva Lambistos Casado*

*100564888 -\> Noah Emmanuel Furup*

Universidad Carlos III de Madrid\
Master in Computational Social Sciences\
Academic year 2025–2026
