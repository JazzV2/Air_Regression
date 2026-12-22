# Air Quality Analysis & Regression (AirQualityUCI)

A project focused on exploratory data analysis (EDA), data cleaning, and regression modeling on the **AirQualityUCI** air quality dataset. The primary goal is to examine correlations between readings from expensive reference analyzers (`GT`) and lower-cost metal-oxide sensors (`PT08`), then compare regression models trained on different feature sets.

## 📁 Data Source & Structure

The source file (`data/AirQualityUCI.csv`) contains hourly pollutant concentration and weather measurements (temperature, humidity) collected between **March 2004 and April 2005**.

Key feature groups in the dataset:
* **GT (Ground Truth):** Reference analyzer measurements (`CO(GT)`, `C6H6(GT)`, `NOx(GT)`, `NO2(GT)`, `NMHC(GT)`).
* **PT08:** Lower-cost metal-oxide sensor readings (`PT08.S1(CO)`, `PT08.S2(NMHC)`, `PT08.S3(NOx)`, `PT08.S4(NO2)`, `PT08.S5(O3)`).
* **Weather:** Temperature (`T`), relative humidity (`RH`), and absolute humidity (`AH`).

## 🛠️ Analysis Pipeline

1. **Loading & Initial Formatting:**
   * Handled `;` delimiters and converted decimal commas (`,`) to dots (`.`).
   * Dropped empty columns (`Unnamed`) and cast numeric columns to `float64`.
   * Combined `Date` and `Time` into a single `Datetime` column parsed as `datetime64`.

2. **Data Cleaning:**
   * Verified timestamp uniqueness (no duplicates) and time-series continuity (consistent 1-hour intervals).
   * Removed 114 completely empty rows caused by CSV formatting.
   * Replaced `-200` sentinel values (missing measurements per the dataset documentation) with `NaN`.
   * Excluded `NMHC(GT)` from modeling due to severe missingness (only 914 valid readings out of 9,357).

3. **Correlation Analysis & Modeling Approach:**
   The project is set up to experimentally compare three regression setups:
   * Training on reference sensor readings (`GT`) only.
   * Training on low-cost sensor readings (`PT08`) only.
   * Training on combined features (after visually checking linearity vs. non-linearity across sensor pairs).

## 🧰 Tech Stack

* **Data Processing:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Statistics & Time Series:** `scipy`, `statsmodels`
* **Machine Learning:** `scikit-learn` (`LinearRegression`, `Ridge`, `PolynomialFeatures`, `StandardScaler`, `Pipeline`)
