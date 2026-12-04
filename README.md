# MetroPT-3 Predictive Maintenance Dashboard (Vercel build)

A web app that estimates the probability of an air compressor failure from sensor readings, built on the MetroPT-3 dataset. You adjust 30 inputs (sensor values plus engineered features), and a Flask API scores them with a Random Forest classifier against a tuned threshold. A React frontend shows the prediction, the model comparison metrics and the feature importances. This repository is the build prepared for Vercel.

## How this repo relates to `MteroPT-3`

The two repositories hold the same app with the same React pages.

- **`MteroPT-3`** is the local, full version.
  - Flask loads the joblib model files.
  - It runs both Random Forest and XGBoost and averages them into an ensemble.
  - Routes are served under `/api/`.
  - It includes a Streamlit version.
- **This repo (`metropt3-dashboard`)** serves **Random Forest only**.
  - `tools/export_vercel_artifacts.py` exports the trained Random Forest (100 trees), its feature importances, threshold, feature list and sample input to gzipped JSON in `vercel_artifacts/`.
  - `model_api.py` then scores inputs by walking each tree in pure Python, with no scikit-learn at runtime, so the serverless function stays within Vercel's bundle size limit.
  - XGBoost is disabled. The `xgb` and `ensemble` fields in responses repeat the Random Forest values and are marked unavailable.
  - The joblib files in `saved_models/` are kept as the export source.

## Key features

- **Failure prediction (`POST /predict`):** the Random Forest probability is the mean of the per-tree leaf class ratios, classified as failure at the saved threshold (0.7198).
- **Sample input (`GET /sample`):** default values for every feature.
- **Feature importance (`GET /feature-importance`):** the Random Forest's top 10 features.
- **Model metrics (`GET /model-metrics`):** hard-coded values (see below).
- **Health check (`GET /health`):** reports the feature count and which models are enabled.
- **React pages:** Predict, Models and Features (`src/web/pages/`).

## Architecture

```
React (Vite) frontend --/api/*--> Vercel Python function api/index.py (imports model_api.app)
                                       |
                        vercel_artifacts/*.json.gz (RF trees, threshold, features, sample)

Local development: Vite proxy rewrites /api/* to http://127.0.0.1:5050/* (prefix stripped)
```

## Tech stack

- **Frontend:** React 19, TypeScript, Vite 7, Tailwind CSS 4 and wouter. The project started from a Runable website template, with a Hono proxy for Cloudflare Workers in `src/api/index.ts`.
- **API:** Flask, flask-cors and gunicorn (`requirements.txt`). The only other modules used are Python's standard `gzip` and `json`.
- **Export tool:** joblib and scikit-learn (needed only to run `tools/export_vercel_artifacts.py`).

## Model and data details

- **Target:** binary failure classification (normal or failure).
- **30 input features** (`vercel_artifacts/features.json.gz`):
  - 15 raw signals: TP2, TP3, H1, DV_pressure, Reservoirs, Oil_temperature, Motor_current, COMP, DV_eletric, Towers, MPG, LPS, Pressure_switch, Oil_level and Caudal_impulses.
  - `time_diff`.
  - 14 engineered features: 5-step rolling mean and std, first differences and lags 1 and 2 on Motor_current, Oil_temperature, TP2 and TP3.
- **Random Forest:** 100 trees, threshold 0.7198.

## Reported metrics

These are **reported values that are hard-coded** in `model_api.py`. The training and evaluation code, the dataset and the dataset size are not included in this repository, so they cannot be reproduced from it.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|-------|----------|-----------|--------|----|---------|
| Random Forest | 0.9371 | 0.7521 | 0.9074 | 0.8224 | 0.9771 |
| XGBoost | 0.9579 | 0.8929 | 0.8384 | 0.8648 | 0.9711 |
| LSTM | 0.8291 | 0.4834 | 0.6286 | 0.5465 | 0.8448 |
| Transformer | 0.7978 | 0.4221 | 0.6343 | 0.5068 | 0.8081 |

In this build only the Random Forest is served. The API also returns RUL figures (MAE 4.3, RMSE 6.57, R2 0.6455). However, the RUL model was removed (it is listed in `.gitignore`), and the dashboard makes no RUL predictions.

## Project structure

```
metropt3-dashboard/
├── model_api.py                    # Flask API, pure-Python RF inference
├── api/index.py                    # Vercel entry point (imports model_api.app)
├── vercel.json                     # Vercel build, function and rewrite config
├── Dockerfile                      # gunicorn container for the API (port 8080)
├── tools/export_vercel_artifacts.py
├── vercel_artifacts/               # gzipped JSON model artifacts
├── saved_models/                   # joblib source models (RF, XGBoost, scaler, thresholds)
├── src/web/                        # React app: pages/Predict, Models, Features
├── src/api/index.ts                # Hono proxy (Cloudflare Workers template)
├── vite.config.ts                  # dev proxy /api -> 127.0.0.1:5050 (prefix stripped)
└── requirements.txt
```

## Setup and running

Requirements: Python 3.9+ and Node.js 18+ (or Bun).

```bash
pip install -r requirements.txt
npm install
python3 model_api.py      # API on http://127.0.0.1:5050
npm run dev               # frontend on http://localhost:5173
```

Optionally load the artifacts from another folder with `MODELS_DIR=/absolute/path/to/artifacts`.

To regenerate `vercel_artifacts/` from `saved_models/`, install scikit-learn and joblib, then run:

```bash
python tools/export_vercel_artifacts.py
```

### Environment variables

- **API:** `MODELS_DIR` and `PORT`.
- **`download_models.sh`:** `MODELS_DIR`, `FEATURES_URL`, `RF_MODEL_URL`, `RF_THRESHOLD_URL`, `SAMPLE_INPUT_URL`, `SCALER_URL`, `XGB_MODEL_URL` and `XGB_THRESHOLD_URL`.
- **`.env.example` (from the template):** `BETTER_AUTH_SECRET`, `AI_GATEWAY_BASE_URL`, `AI_GATEWAY_API_KEY` and `AUTUMN_SECRET_KEY`. The model app does not use these.

## Tests

There are no automated tests.

## Deployment

- **Vercel (`vercel.json`):**
  - The Vite build outputs to `dist`.
  - The Python function `api/index.py` gets 2048 MB of memory and a 60 s maximum duration, and includes only `model_api.py` and the gzipped artifacts.
  - Every path that does not start with `api/` is rewritten to `index.html`.
- **Docker:** `Dockerfile` runs `gunicorn model_api:app` on port 8080 (Python 3.11).
- **Runable:** `website.config.json` points to a Runable preview host (`*.runable.site`).

**`/api` routing on Vercel (fixed 4 December 2026).** `vercel.json` rewrites `/api/*` to `api/index.py`, which strips the `/api` prefix before Flask handles the request, so the prefix-free Flask routes work in production. Every Vercel deploy from April to December 2026 had failed schema validation because `includeFiles` and `excludeFiles` were arrays. They are now glob strings, and the live site at https://metropt3-dashboard.vercel.app returns 200 for `/api/health` and `/api/model-metrics`.

## Limitations and next steps

- Confirm the Vercel routing, or register the Flask routes under `/api` as `MteroPT-3` does.
- XGBoost is not served in this build. Exporting it in the same way would restore the ensemble.
- The metrics are hard-coded. Add the training notebook, the dataset split and the evaluation outputs so they can be reproduced.
- Remove the RUL figures or back them with code.
