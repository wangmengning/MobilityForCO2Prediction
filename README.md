# MobilityForCO2Prediction 

This repository provides the main code and processed data used in our paper, **[Inferring carbon emissions from human mobility data](https://doi.org/10.1016/j.xinn.2026.101501)**. The two Jupyter notebooks demonstrate how to estimate daily CO₂ emissions across 366 cities in China using mobility network features, population, and geographic coordinates.

**Citation:** Wang, M., Zhang, X., Tan, S., Zhang, Q., Sai, B., Cai, M., Guo, S., Yao, W., Wrathall, D., Obersteiner, M., Li, M., Qiu, S., Chen, X., & Lu, X. (2026). Inferring carbon emissions from human mobility data. *The Innovation, 7*(11), 101501.\
**Full article:** <https://doi.org/10.1016/j.xinn.2026.101501>\
**Supplemental information:** <https://ars.els-cdn.com/content/image/1-s2.0-S2666675826002481-mmc1.pdf>

[![Graphical Abstract](graphical-abstract.png)](https://doi.org/10.1016/j.xinn.2026.101501)
*Graphical abstract from [Wang et al. (2026)](https://doi.org/10.1016/j.xinn.2026.101501). © 2026 The Authors. Reproduced unchanged under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).*


# Run the notebooks

The notebooks compare two ways of splitting the same 60 days of observations into training and test sets. Each estimates emissions from domestic aviation, ground transportation, and all sources combined.

| Notebook | How the test set is selected | Output in `code/` |
| --- | --- | --- |
| [Strategy 1](code/LGBM-strategy1.ipynb) | Randomly hold out 20% of all city–day observations. | `res_lgbm_s1.csv` |
| [Strategy 2](code/LGBM-strategy2.ipynb) | Hold out 12 of the 60 days, keeping all cities from each day together. | `res_lgbm_s2.csv` |


# Computational environment

The original analysis used Python 3.7.4 and Jupyter Notebook with Anaconda (conda 4.12.0) on 64-bit Windows. The notebooks use the LightGBM 3.x training API.

| Package | Version | Package | Version |
| --- | --- | --- | --- |
| LightGBM | 3.0.0 | scikit-learn | 0.24.1 |
| NumPy | 1.21.5 | pandas | 1.3.5 |
| SciPy | 1.7.3 | Matplotlib | 3.4.2 |
| NetworkX | 2.6.1 | seaborn | 0.12.1 |
| XGBoost | 1.6.2 | tqdm | 4.36.1 |


# Data availability

The notebooks use four files in [`data/`](data/) for the China analysis, covering January 1 through February 29, 2020.

| File | Contents | Join key |
| --- | --- | --- |
| [`node features.csv`](data/node%20features.csv) | 17 mobility network features for each city and day | `city`, `day` |
| [`global features.csv`](data/global%20features.csv) | 8 network features for each day | `day` |
| [`city_long_lan_pop.csv`](data/city_long_lan_pop.csv) | City coordinates and population | `city` |
| [`GRACED_China.csv`](data/GRACED_China.csv) | Daily CO₂ emission estimates from the GRACED inventory | `city`, `day` |
