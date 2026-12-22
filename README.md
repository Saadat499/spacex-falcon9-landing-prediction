# SpaceX Falcon 9 first stage landing prediction

This is my capstone project for the IBM Data Science Professional Certificate. It uses launch data from 2010 to 2020 to predict whether the Falcon 9 first stage will land.

## Main results

- 60 of 90 Falcon 9 launches landed the first stage (66.7%).
- KSC LC-39A has the highest success rate, at 77%.
- Logistic regression, SVM, decision tree and KNN all reach 83.3% accuracy on the test set of 18 launches.
- 21 of the 30 launches labelled as failures had no recorded landing attempt. When a landing was attempted, 87% succeeded.
- A simple rule, "the booster has landing legs", matches the test accuracy of all four models.

## Files

| File | Contents |
|---|---|
| `01_data_collection_api.ipynb` | Data collection with the SpaceX API |
| `02_web_scraping.ipynb` | Web scraping from Wikipedia |
| `03_data_wrangling.ipynb` | Data wrangling and the landing label |
| `04_eda_sql.ipynb` | Exploratory analysis with SQL |
| `05_eda_data_visualization.ipynb` | Charts and feature engineering |
| `06_launch_site_map_folium.ipynb` | Interactive launch site maps |
| `07_spacex_dash_app.py` | Plotly Dash dashboard |
| `07_plotly_dash_lab.md` | Dashboard lab instructions and answers |
| `08_machine_learning_prediction.ipynb` | Classification models |
| `SpaceX_Capstone_Presentation.pdf` | Final presentation |
| `SpaceX_Capstone_Presentation.pptx` | Editable version of the presentation |

## Running the project

Notebooks 05, 06 and 08 are written for JupyterLite, the browser-based environment used in the course.

To run the dashboard, download [spacex_launch_dash.csv](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/datasets/spacex_launch_dash.csv) into this folder. Then run:

```
pip install pandas dash
python 07_spacex_dash_app.py
```

Open http://127.0.0.1:8050 in a browser.
