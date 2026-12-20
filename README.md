# spacex-falcon9-capstone# SpaceX Falcon 9 First Stage Landing Prediction

**Author:** Judrich Imoedemhe  
**Course:** IBM Data Science Professional Certificate — Applied Data Science Capstone

## Project Overview
This project analyzes historical SpaceX Falcon 9 launch data to predict whether the first stage booster will land successfully. Predicting landing success helps estimate true launch costs, as booster reusability drives SpaceX's cost advantage over competing launch providers.

## Methodology
1. **Data Collection:** SpaceX REST API (`GET` requests + JSON normalization) and web scraping from Wikipedia using `BeautifulSoup`.
2. **Data Wrangling:** Filtered to 90 Falcon 9 launches, handled missing values in `PayloadMass` and `LandingPad`, and created the binary target variable `Class`.
3. **Exploratory Data Analysis (SQL & Visual):** Queried `SPACEXTBL` with SQL and visualized relationships across `FlightNumber`, `PayloadMass`, `Orbit`, and `LaunchSite` using Matplotlib and Seaborn.
4. **Interactive Visual Analytics:** Mapped launch site coordinates and proximity using Folium (`Marker`, `Circle`, `MarkerCluster`) and built a Plotly Dash dashboard with dropdown/slider filters.
5. **Predictive Modeling:** Standardized features with `StandardScaler`, split 80/20 (72 train / 18 test records), and tuned Logistic Regression, SVM, Decision Tree, and KNN models with `GridSearchCV` (10-fold CV).

## Key Results
- **Overall Landing Success Rate:** ~67% across 90 Falcon 9 launches.
- **Most Active Launch Site:** `CCAFS SLC 40` (55 launches).
- **Most Common Successful Outcome:** `True ASDS` (41 launches).
- **Model Accuracy:** Tuned classification models achieved **83.33%** test accuracy on the 18-record holdout set.

## Repository Contents
- `README.md` — Project summary and methodology overview.
- *(Upload your capstone `.ipynb` notebooks and `spacex_capstone_presentation.pdf` here as you finish organizing them.)*
