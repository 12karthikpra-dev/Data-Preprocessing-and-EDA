# 🏠 Housing Price Analysis

An end-to-end exploratory data analysis and price prediction project on a residential housing dataset of 545 properties.

## 📋 Overview

This project explores what drives housing prices using a dataset of 545 properties described by 13 features — price, area, bedrooms, bathrooms, stories, and amenities like air conditioning, basement, and furnishing status.

The analysis covers the full pipeline: data cleaning → exploratory analysis → outlier detection → predictive modeling.

## 📊 Dataset

| | |
|---|---|
| **Rows** | 545 |
| **Columns** | 13 |
| **Target variable** | `price` |

**Features:**
- `area`, `bedrooms`, `bathrooms`, `stories`, `parking` — numerical
- `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea` — binary (yes/no)
- `furnishingstatus` — categorical (furnished / semi-furnished / unfurnished)

The dataset had **no missing values and no duplicate rows**.

## 🔍 Analysis Steps

1. **Data Cleaning** — converted yes/no columns to binary, standardized text
2. **Univariate Analysis** — distribution of each numerical and categorical feature
3. **Bivariate Analysis** — numerical vs. numerical, numerical vs. categorical, categorical vs. categorical
4. **Multivariate Analysis** — correlation heatmap, pair plots, hue-based scatter plots
5. **Outlier Detection** — compared the IQR method vs. the 3-sigma (empirical) rule
6. **Predictive Modeling** — trained and compared Linear Regression, Ridge Regression, and Random Forest

## 📈 Key Findings

- **Area** (corr. 0.54) and **bathrooms** (corr. 0.52) are the strongest predictors of price
- Homes with **air conditioning, furnishing, or a preferred-area location** sell at higher prices
- Outlier counts varied by method: **82 rows** flagged by IQR vs. **23 rows** by 3-sigma — they catch different shapes of unusual data

### Model Comparison

| Model | MAE | RMSE | R² |
|---|---|---|---|
| **Linear Regression** | 970,043 | 1,324,507 | **0.653** |
| Ridge | 970,724 | 1,325,417 | 0.652 |
| Random Forest | 1,012,763 | 1,389,548 | 0.618 |

Linear Regression performed best, explaining ~65% of the variance in price, with residuals centered around zero (no systematic bias).

## 🛠️ Tech Stack

- Python
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook housing_analysis.ipynb
```

## 📁 Repository Structure

```
.
├── Housing.csv              # Dataset
├── housing_analysis.ipynb   # Main analysis notebook
├── requirements.txt         # Python dependencies
└── README.md
```

## 📌 Future Improvements

- Feature engineering (e.g., price per sq. ft. as a model input)
- Hyperparameter tuning for Random Forest
- Try gradient boosting models (XGBoost, LightGBM)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
