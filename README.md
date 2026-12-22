<p align="center"><img src="images/header.png" alt="" width="100%"></p>

# Housing prices: which features come with a higher price?

Uses correspondence analysis, clusters and regression to understand 545 houses: what goes together in cheap and expensive ones, and how much each feature is associated with the price.

![Map of house features and price](images/mca_map.png)

## Result

| House profile | Houses | Median price | Median area | Price per area |
|---|---|---|---|---|
| Small and simple | 304 | 3.68 million | 3,750 | 962 |
| Large and simple | 123 | 4.97 million | 6,600 | 821 |
| **Large and complete** | 118 | **6.63 million** | 6,323 | 1,113 |

- **Size is not everything.** With almost the same area, complete houses have a median price 33% higher than simple ones.
- **Area is still the feature most related to the price**, followed by bathrooms and air conditioning.
- **When the other features stay the same**, air conditioning and one more bathroom come with a price about 18% to 19% higher.

![Price difference of each feature](images/price_difference.png)

## How it works

1. **Fair comparison:** every feature is compared with the price by correlation and by Cramér's V, always with two groups.
2. **Map:** multiple correspondence analysis (MCA) with 8 features. The price is placed on the map only afterwards. With the Greenacre correction, the map shows 83% of the information.
3. **Profiles:** K-Means groups the houses by their position on the map.
4. **Regression:** estimates the price difference of each feature, with confidence intervals. It explains 67% of the price variation in houses it did not see.

## Project structure

```text
├── data/
│   └── raw/                       place for the Kaggle file
├── notebooks/
│   └── housing_analysis.ipynb     full analysis
├── images/                        charts created by the notebook
├── requirements.txt
└── LICENSE
```

## Run it

```bash
git clone https://github.com/yuhmoreira/housing-correspondence-analysis.git
cd housing-correspondence-analysis
pip install -r requirements.txt
```

Download `Housing.csv` from [Kaggle](https://www.kaggle.com/datasets/abdullahmeo/housing-price-prediction), save it in `data/raw` and open `notebooks/housing_analysis.ipynb`.

## Limitations

- The data does not inform the city, the year, the currency or the age of the houses.
- The results show association, not cause: installing air conditioning does not guarantee a higher price.
- The number of profiles is a choice. Other numbers had similar quality.

---

Made by [Rogerson Moreira](https://github.com/yuhmoreira). MIT License for the code.
