# MIS-545-Healthcare-Prediction-Project

#Final Project for MIS 545

## Files:
- 'TEST_Version_HY_run.ipynb' - main analysis notebook
- 'LOA_Exploratory_Data_Analysis.ipynb' - exploratory data analysis notebook
- 'loa_enriched' - combined main file
- 'census_acs2024.csv' - census data
- 'loa-us-healthcare-price-benchmarks.csv' -loa bench marks

- ## how to run
- The outputs should be saved. Open the notebook in Google Colab (click the "Open in Colab" badge or upload the .ipynb) and choose Runtime → Run all.

-## how to build loa enriched 

"""Join Census ACS 2020-2024 5-year demographics onto the Loa price benchmarks.

Inputs (same folder):
  loa-us-healthcare-price-benchmarks.xlsx   the Loa file
  census_acs2024.csv                        city- and state-level ACS values
Output:
  loa_enriched.csv   (Loa's original 17 columns + 7 city_ and 7 state_ Census columns)
"""
import pandas as pd

loa = pd.read_excel("loa-us-healthcare-price-benchmarks.xlsx", dtype={"cpt_codes": str})
census = pd.read_csv("census_acs2024.csv")

demo_cols = ["population", "median_age", "median_income", "poverty_rate",
             "uninsured_rate", "pct_bachelors", "median_rent"]

## City-level Census values, joined on Loa's "location" column (e.g. "Phoenix, AZ")
city = (census[census["level"] == "city"]
        .rename(columns={"key": "location"})[["location"] + demo_cols]
        .rename(columns={c: "city_" + c for c in demo_cols}))

## State-level Census values, joined on Loa's "state" column (e.g. "AZ")
state = (census[census["level"] == "state"]
         .rename(columns={"key": "state"})[["state"] + demo_cols]
         .rename(columns={c: "state_" + c for c in demo_cols}))

df = loa.merge(city, on="location", how="left").merge(state, on="state", how="left")

print(df.shape, "rows missing Census data:", df.isna().any(axis=1).sum())
df.to_csv("loa_enriched.csv", index=False)
