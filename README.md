# Indian Crime Data Analysis

This project explores an Indian crime dataset using Python to look for patterns across cities, years, crime categories, victim demographics, and case outcomes. I used pandas for cleaning and analysis, and Seaborn/Matplotlib to create visualisations that make the results easier to explore.

## Explore the project

- **Run it in Google Colab:** [Open the Indian Crime Analysis notebook](https://colab.research.google.com/drive/1Hp9EEHYrfic0g--R9f-zWZFGbR62ntg8?usp=sharing)
- **Source code:** [`indian_crime.py`](./indian_crime.py)

Open the Colab notebook to explore the analysis interactively. The Python file is included here so the code is easy to review, download, and run locally.

## What I explored

- **City-level crime counts:** Cities with the highest and lowest numbers of recorded incidents in the dataset.
- **Yearly trends:** How recorded incidents change over time, including a comparison of crime descriptions from 2020 to 2023.
- **Case closure:** Closure rates by city and crime domain, plus the overall closure rate.
- **Victim demographics:** Victim age groups and gender across crime domains.
- **Police deployment:** Average number of police deployed by case status.
- **Violent crime patterns:** The share of recorded incidents classified as violent crime in each city.
- **Crime descriptions and weapons:** Common crime descriptions by city and the weapons recorded in violent-crime cases.

## Visualisations

The script creates charts for:

- Top 10 cities by number of recorded crimes
- Yearly crime incident trends
- Victim age distribution by gender
- Case closure rate by crime domain
- Most frequently recorded weapons
- Police deployment compared with case status

## Tools and libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Run locally

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. Place `crime_dataset_india.csv` in the same folder as `indian_crime.py`.
4. Run the script:

   ```bash
   python indian_crime.py
   ```

The script expects the dataset file to be named `crime_dataset_india.csv`. That CSV is not included automatically with the Python script, so add it to the repository only if you have permission to redistribute it. Otherwise, download it from the dataset's original source and place it beside the script.

## A note on interpretation

This is an exploratory analysis of the records available in the dataset. City comparisons in this project use **recorded incident counts**, not population-adjusted crime rates. The results should not be treated as official crime statistics or used on their own to compare the safety of cities. Data coverage, definitions, and reporting practices can affect the patterns seen.

---

Built as a Python data analysis project to practise data cleaning, grouping, exploratory analysis, and visualisation.
