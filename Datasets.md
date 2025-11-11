1. Ziya, "EV Charging Grid Optimization Dataset," Kaggle, 2024. [Online]. Available: https://www.kaggle.com/datasets/ziya07/ev-charginggrid-optimization-dataset

2. [EVI-X Modeling Suite of Electric Vehicle Charging Infrastructure Analysis Tools | Transportation and Mobility Research | NREL](https://www.nrel.gov/transportation/evi-x)

3. [EVI-Pro: Electric Vehicle Infrastructure – Projection Tool | Transportation and Mobility Research | NREL](https://www.nrel.gov/transportation/evi-pro)

4. ACN Dataset: https://ev.caltech.edu/research?utm_source

5. ACN-Sim: https://authors.library.caltech.edu/records/s94ac-pr864?utm_source=chatgpt.com

6. Adaptive Charging Network Research Portal: https://ev.caltech.edu/research?utm_source=chatgpt.com

7. UrbanEV: https://www.nature.com/articles/s41597-025-04874-4

8. Stable.auto: https://stable.auto/tour?hs=1&submissionGuid=989ffe7a-80f3-45ab-85aa-1414acd98e09

9. US GOV Datasets: https://afdc.energy.gov/data_download


Ontario Based Data For Custom Dataset:
1. [New Canadian Vehicle Registration by Quarter](https://www150.statcan.gc.ca/t1/tbl1/en/cv.action?pid=2010002501)

2. [2017-2023 Ontario Active Electric Vehicle Registration](https://www150.statcan.gc.ca/t1/tbl1/en/cv.action?pid=2310030801)

3. [Ontario Buildings Database](https://www150.statcan.gc.ca/n1/pub/34-26-0001/342600012018001-eng.htm?utm_source=chatgpt.com)

4. [EV in Ontario](https://open.canada.ca/data/en/dataset/b5696d0c-4b7a-4c64-b546-cad4117a1774?utm_source=chatgpt.com)

5. [EV in Ontario by FSA](https://data.ontario.ca/dataset/electric-vehicles-in-ontario-by-forward-sortation-area/resource/0fd6cb0a-18e0-4297-9a70-1aa87b6fbb11)


Understanding the Postgres Data:
View: core.v.ml_csd_features

Column Explanations:

csduid – Unique ID for the Census Subdivision (join key to StatsCan or other geo data).

csdname – The municipality name.

prov_terr – Province/Territory code (for Toronto it’ll be ON).

bldg_count – Number of buildings in that CSD (from proxy building stock).

total_units_proxy – Total estimated housing units or building units (proxy, derived from building datasets).

total_area_m2 – Total building floor area in square meters.

cum_ev_total_alloc – Cumulative number of EVs allocated/registered in that area up to the current period.

l2_ports_needed – Estimated number of Level 2 chargers required (based on EV adoption + buildings).

dcfc_ports_needed – Estimated number of DC fast chargers needed.

avg_units_per_bldg – Proxy density metric: average number of units per building (helps show density).

ev_per_unit_proxy – Number of EVs per housing unit proxy (good indicator of charger demand pressure).

l2_per_unit_proxy – Needed L2 chargers per unit (charger intensity).

dcfc_per_unit_proxy – Needed DCFC chargers per unit (fast-charger intensity).

period – The reporting period (latest quarter).

How to Use for ML

These features let your model learn demand drivers at a municipal level.

Example: Use cum_ev_total_alloc, ev_per_unit_proxy, and avg_units_per_bldg as predictors of future charger installs.

l2_ports_needed and dcfc_ports_needed are good target variables if you want supervised training.


Toronto Apartment Dataset
https://open.toronto.ca/dataset/apartment-building-registration/

EV Adoption Forecasting Data:
https://www150.statcan.gc.ca/t1/tbl1/en/cv.action?pid=2010002501

