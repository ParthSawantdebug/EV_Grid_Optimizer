# ⚡ Pune EV Smart Grid Command Center

## Overview
The Pune EV Smart Grid Command Center is an advanced simulation and visualization tool designed to optimize the placement and load distribution of Electric Vehicle (EV) charging stations across Pune. 

By combining geospatial analysis, deep learning for demand forecasting, and genetic algorithms for dynamic load balancing, this system ensures the local power grid remains stable even during peak EV charging hours. It effectively prevents grid failure by dynamically negotiating power distribution across multiple charging providers.

## Repository Structure
This repository contains the complete pipeline, from raw data processing and model training to the final interactive dashboard:

* **`01_eda_and_cleaning.ipynb`**: Exploratory Data Analysis (EDA) and data preprocessing pipeline for historical EV charging data.
* **`02_lstm_training.ipynb`**: Deep Learning notebook detailing the architecture, training, and evaluation of the Recurrent Neural Network (LSTM) used for time-series grid forecasting.
* **`03_genetic_algo_tests.ipynb`**: Benchmarking and isolated testing of the DEAP-based Genetic Algorithm used for dynamic load allocation.
* **`charging_data.csv`**: The foundational dataset containing historical charging metrics and station capacities.
* **`ev_lstm_weights.pth`**: Saved PyTorch model weights for the trained LSTM forecaster.
* **`app.py`**: The main Streamlit application featuring the interactive GIS map, AI simulation engine, and model comparison dashboard.

## Key Features
* **GIS Master Plan:** Interactive Folium mapping of proposed EV infrastructure across 15 key Pune districts, highlighting grid bottlenecks via capacity heatmaps.
* **AI Grid Balancer (Genetic Algorithm):** Simulates peak-hour power demands and triggers a Genetic Algorithm (via the DEAP library) to evolve power distribution schedules. It maximizes power allocation while strictly adhering to a 75% safe-grid threshold.
* **LSTM Forecasting:** Utilizes an LSTM network built to understand temporal sequences, outperforming traditional ML models (SVR, Random Forest) in predicting consecutive peak loads.

## Tech Stack
* **Dashboard & GIS:** Streamlit, Folium, `streamlit-folium`
* **Deep Learning & ML:** PyTorch (LSTM), Scikit-Learn
* **Optimization Algorithm:** DEAP (Distributed Evolutionary Algorithms in Python)
* **Data Engineering:** Pandas, NumPy, Matplotlib

## Execution
To run the interactive command center locally:

1. Clone the repository:
   ```bash
   git clone [https://github.com/ParthSawantdebug/EV_Grid_Optimizer.git](https://github.com/ParthSawantdebug/EV_Grid_Optimizer.git)
