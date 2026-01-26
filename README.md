#  HYDRO-VISION: Burdur Lake Drought Analysis & Early Warning System

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Samsung Innovation Campus](https://img.shields.io/badge/Program-Samsung%20Innovation%20Campus-blue)
![SDG](https://img.shields.io/badge/SDG-6%20%7C%209%20%7C%2013%20%7C%2015-green)

---

##  Overview
**Hydro-Vision** is a capstone project developed within the **Samsung Innovation Campus (DS4SDGs)** program in partnership with **UNDP**. The project aims to address the critical shrinking of Burdur Lake, a Ramsar site in Turkey.

By fusing **Remote Sensing (RS)** techniques with **Machine Learning (ML)**, we developed a comparative analysis framework to forecast water surface area loss up to 2028 and monitor ecological risk factors using spectral indices.

---

##  Key Objectives
* **Monitor:** Analyze 9 years of Sentinel-2 data (2017-2025) using **NDWI** and **NDCI** indices.
* **Forecast:** Predict future water levels using a multi-model approach (**Linear Regression, ARIMA, ETS, GPR**).
* **Compare:** Evaluate the performance of statistical vs. machine learning models on short time-series data.
* **Warn:** Detect anomalies (e.g., the 2024 risk spike) to alert decision-makers.

---

##  Methodology

### 1. Data Acquisition & Processing
* **Source:** ESA Sentinel-2 L2A Satellite (Copernicus Hub), Google Earth Engine (GEE)
* **Processing:** Cloud Masking, ROI Extraction, and SWIR Fusion for precise water masking.
* **Indices:**
    * **NDWI:** Normalized Difference Water Index (Water boundary detection).
    * **NDCI:** Normalized Difference Chlorophyll Index (Algae/Eutrophication detection).

### 2. Time-Series Forecasting Models (The Multi-Model Approach)
We implemented four distinct algorithms to validate our predictions:

* **Linear Regression:** Used as a baseline model to establish the general long-term decline trend.
* **ARIMA (Auto-regressive Integrated Moving Average):** Employed to capture linear trends and dependencies in the historical data.
* **ETS (Error Trend Seasonality - Holt’s Method):** Selected specifically for its effectiveness on short time-series data (2017-2025), focusing on the trend component.
* **Gaussian Process Regression (GPR):** An advanced Machine Learning based regression used to model non-linear relationships and provide **Uncertainty Estimation** (Confidence Intervals ±2σ).

---

##  Key Findings & Results

###  The Decline Trend
Our analysis confirmed a systematic loss of water surface area. The lake has shrunk from **~145 km² (2017)** to **~110 km² (2025)**.

###  Model Comparisons (2028 Projections)
According to our comparative analysis, the models predict the following surface areas for 2028:

| Model | 2028 Prediction (km²) | Insight |
| :--- | :--- | :--- |
| **Linear Regression** | **110.399** | Predicts the steepest decline. |
| **ETS** | **110.837** | Consistent with the linear trend. |
| **ARIMA** | **112.489** | Slightly more conservative decline. |
| **GPR** | **115.144** | Suggests potential stabilization but with wider uncertainty intervals. |

###  Conclusion
All models agree on a continued recession. Without intervention, Burdur Lake is projected to lose significantly more volume by 2030, threatening the local ecosystem and biodiversity.

---

##  Team

* **Miray Hozer**
* **Beyza Bayrak**
* **Elif Nur Şahan**
