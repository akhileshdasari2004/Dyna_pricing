# Dynamic Pricing

## Overview

Dynamic pricing for ride-sharing using historical data and ML: predictive pricing, real-time adjustments, and customer behavior analysis.

## Features

- Predictive pricing model (Random Forest)
- Real-time price adjustments
- Demand/supply elasticity estimation
- Optional experiment tracking with Weights & Biases

## Data

- **Dataset:** [Dynamic Pricing Dataset](https://www.kaggle.com/datasets/arashnic/dynamic-pricing-dataset) on Kaggle
- **Features:** Riders/drivers count, location type (urban/suburban/rural), loyalty status, booking time, vehicle type, historical pricing

## Setup

1. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Train the model:**
   ```bash
   cd src && python main.py
   ```

4. **Run with Docker** (optional):
   ```bash
   docker build -t dynamic-pricing .
   docker run -p 8000:8000 dynamic-pricing
   ```

## Project structure

- `src/` — training pipeline, preprocessing, model, dynamic pricing logic
- `app/` — FastAPI app for serving predictions
- `data/` — dataset (add the Kaggle CSV here)
- `models/` — saved model artifacts

## Notes

- Hyperparameter tuning uses Grid Search on the Random Forest regressor.
- To use Weights & Biases, set your entity in `src/main.py` (`wandb.init(..., entity="your-entity")`) or leave it unset to run offline.

---

**Repo:** [Dyna_pricing](https://github.com/akhileshdasari2004/Dyna_pricing)
