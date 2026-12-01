<div align="center">

# 📈 Stock Price Prediction System

**A full-stack quantitative equity analytics & autoregressive LSTM forecasting platform built with Next.js, FastAPI, and ONNX Runtime.**

[![Next.js](https://img.shields.io/badge/Next.js-16.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-Inference-005CED?style=for-the-badge&logo=onnx&logoColor=white)](https://onnxruntime.ai/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Vercel-Serverless_Ready-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Tech Stack](#-tech-stack) •
[Quick Start](#-quick-start) •
[API Reference](#-api-reference) •
[Model & Methodology](#-model--methodology) •
[Deployment](#-deployment)

</div>

---

## Overview

**Stock Price Prediction System** bridges deep-learning time-series forecasting with modern serverless web engineering. Rather than shipping heavyweight TensorFlow binaries to production, the stacked **LSTM (Long Short-Term Memory)** network is trained offline and exported to **ONNX** (`lstm_model.onnx`), delivering low-latency CPU inference inside a FastAPI microservice that deploys seamlessly alongside a Next.js 16 App Router frontend on Vercel.

Users can explore historical OHLCV market data across **1,756+ local NSE equities**, **54 NSE market indices**, the **S&P 500**, or **any live global ticker via Yahoo Finance**, inspect real-time technical indicators, backtest model accuracy on a trailing holdout slice, and generate **7-, 30-, or 90-business-day autoregressive forecasts** with one-click CSV export.

---

## ✨ Key Features

- **5 Multi-Market Data Modes**
  - **Predefined US Equities**: Instant access to `AAPL`, `GOOG`, `MSFT`, and `AMZN`.
  - **Local NSE Scrips**: Offline-ready coverage of **1,756** Indian NSE-listed equities (`backend/Datasets/SCRIP/`), automatically mapped to company names via `NSE Symbols.CSV`.
  - **Local NSE Indices**: **54** benchmark & sectoral indices (`NIFTY 50`, `NIFTY BANK`, `NIFTY IT`, `INDIA VIX`, etc.).
  - **Local S&P 500 Index**: Historical `SPX` dataset bundled in `backend/Datasets/sp 500.csv`.
  - **Global Live Ticker Search**: Real-time fallback to `yfinance` for any custom symbol (e.g., `TSLA`, `NVDA`, `RELIANCE.NS`) with automatic currency formatting (`$` / `₹`).
- **Autoregressive Multi-Step LSTM Forecasting**
  - Next-trading-day price prediction with expected percentage change.
  - Iterative **7-, 30-, and 90-business-day** rolling forecasts (`freq='B'`) driven by a 60-day lookback window.
- **Technical Analysis & Momentum Signals**
  - Server-computed **SMA 20**, **SMA 50**, **EMA 20**, and **RSI 14** overlays.
  - Automated RSI regime detection (**Overbought `> 70`**, **Oversold `< 30`**, **Neutral `30–70`**).
  - Interactive Recharts composed price/indicator charts and volume histograms.
- **On-the-Fly Holdout Backtesting**
  - Evaluates the model against the trailing **5%** slice of the selected date range, reporting **RMSE**, **MAE**, **MAPE**, and **Forecast Accuracy (`100 - MAPE`)**.
- **Export & Developer Experience**
  - Download generated multi-day projections directly as `<TICKER>_forecast_<N>days.csv`.
  - Dynamic date-range bounds enforcement for local CSV datasets vs. live market history.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend (Next.js 16 + React 19 + Recharts)"]
        UI["Interactive Dashboard<br/>(src/app/page.tsx)"]
    end

    subgraph Routing["API Gateway / Rewrites"]
        Proxy["Dev: next.config.ts -> :8000<br/>Prod: vercel.json -> Serverless"]
    end

    subgraph Backend["FastAPI Inference Service (backend/api/index.py)"]
        API["REST Endpoints<br/>/api/stocks · /api/stock-range<br/>/api/historical · /api/predict"]
        Loader["Data Loader<br/>(utils/data_loader.py)"]
        Pre["Technical Indicators<br/>(utils/preprocessing.py)"]
        Pred["ONNX Predictor<br/>(utils/predictor.py)"]
    end

    subgraph Data["Data & Model Artifacts"]
        CSV["Local Datasets<br/>1,756 Scrips · 54 Indices · S&P 500"]
        YF["Yahoo Finance<br/>(yfinance)"]
        ONNX["lstm_model.onnx<br/>+ scaler.pkl"]
    end

    UI -->|"/api/*"| Proxy --> API
    API --> Loader
    Loader -->|"Local Match"| CSV
    Loader -->|"Online Fallback"| YF
    API --> Pre
    API --> Pred --> ONNX
```

---

## 🛠 Tech Stack

| Layer | Technologies | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Next.js `16.2.10`, React `19.2.4`, TypeScript `5` | App Router UI, client state management, SSR shell |
| **Styling & Icons** | Tailwind CSS `v4`, `lucide-react`, `Geist` fonts | Responsive dark-slate UI & crisp iconography |
| **Visualization** | `recharts` `^3.9.2` | Composed historical/forecast line charts & volume bars |
| **API Framework** | FastAPI, Uvicorn, Pydantic | High-performance typed REST API & CORS middleware |
| **ML Inference** | `onnxruntime` (`CPUExecutionProvider`), `scikit-learn`, `joblib` | Serverless LSTM inference & `MinMaxScaler` transforms |
| **Data & Indicators** | `pandas`, `numpy`, `yfinance` | CSV normalization, live market fetch, SMA/EMA/RSI math |
| **Deployment** | Vercel (`vercel.json`), Docker (`python:3.11-slim`) | Unified serverless hosting or containerized backend |

---

## 📁 Project Structure

```text
StockPricePredictionSystem/
├── backend/
│   ├── api/
│   │   └── index.py                     # FastAPI application & REST endpoints
│   ├── Datasets/
│   │   ├── INDEX/                       # 54 NSE index CSV datasets (NIFTY 50, INDIA VIX, etc.)
│   │   ├── SCRIP/                       # 1,756 NSE equity CSV datasets
│   │   ├── NSE Symbols.CSV              # Scrip-to-company name lookup table
│   │   └── sp 500.csv                   # S&P 500 historical dataset
│   ├── models/
│   │   ├── lstm_model.onnx              # Exported ONNX graph for serverless CPU inference
│   │   ├── lstm_model.keras             # Original Keras model artifact
│   │   └── scaler.pkl                   # Pre-fitted MinMaxScaler (AAPL baseline)
│   ├── notebooks/
│   │   └── stock-market-analysis-prediction-using-lstm.ipynb  # Training & EDA notebook
│   ├── utils/
│   │   ├── data_loader.py               # Local CSV parser & yfinance fallback
│   │   ├── predictor.py                 # ONNX Runtime session, multi-step forecast & metrics
│   │   └── preprocessing.py             # SMA_20, SMA_50, EMA_20, and RSI_14 calculations
│   ├── Dockerfile                       # Production Python 3.11 container image
│   └── requirements.txt                 # Minimal inference dependencies (no TensorFlow)
├── public/                              # Static SVG assets
├── src/
│   └── app/
│       ├── globals.css                  # Tailwind CSS v4 global styles
│       ├── layout.tsx                   # Root layout & Geist typography
│       └── page.tsx                     # Main dashboard, charts, controls & CSV export
├── next.config.ts                       # Local dev proxy (/api/* -> 127.0.0.1:8000)
├── package.json                         # Frontend dependencies & scripts
├── tsconfig.json                        # TypeScript compiler configuration
└── vercel.json                          # Vercel production API rewrite rules
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** `20+` and `npm`
- **Python** `3.11+` and `pip`

### 1. Clone the Repository

```bash
git clone https://github.com/nipunnamburi/Algonive_Stock_Price_Prediction_System.git
cd Algonive_Stock_Price_Prediction_System
```

### 2. Start the Backend (FastAPI + ONNX Runtime)

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

uvicorn api.index:app --reload --host 127.0.0.1 --port 8000
```

> The API will be available at `http://127.0.0.1:8000` with interactive Swagger docs at `http://127.0.0.1:8000/docs`.

### 3. Start the Frontend (Next.js)

In a separate terminal from the repository root:

```bash
npm install
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser. In development mode, [`next.config.ts`](next.config.ts) automatically proxies all `/api/*` requests to `http://127.0.0.1:8000/api/*`.

### Optional: Run Backend via Docker

```bash
cd backend
docker build -t stock-prediction-api .
docker run -p 8000:8000 stock-prediction-api
```

---

## 📡 API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check and server ISO timestamp |
| `GET` | `/api/stocks` | Lists predefined US stocks, local NSE scrips, and local NSE indices |
| `GET` | `/api/stock-range?ticker=AAPL` | Returns `is_local`, `min_date`, `max_date`, and `default_start` bounds |
| `POST` | `/api/historical` | Fetches OHLCV data, company metadata, and SMA/EMA/RSI indicators |
| `POST` | `/api/predict` | Runs 60-day window LSTM inference, multi-step forecast, and test metrics |

<details>
<summary><strong>Example: <code>POST /api/predict</code> Request &amp; Response</strong></summary>

**Request**

```bash
curl -X POST http://127.0.0.1:8000/api/predict \
  -H "Content-Type: application/json" \
  -d '{
    "ticker": "AAPL",
    "start_date": "2021-01-01",
    "end_date": "2025-01-01",
    "forecast_len": 7
  }'
```

**Response (`200 OK`)**

```json
{
  "tomorrow_prediction": 248.92,
  "expected_growth_pct": 0.84,
  "metrics": {
    "available": true,
    "rmse": 4.1285,
    "mae": 3.2140,
    "mape": 1.38,
    "accuracy": 98.62
  },
  "forecast": [
    { "day": 1, "date": "2025-01-02", "prediction": 248.92 },
    { "day": 2, "date": "2025-01-03", "prediction": 249.41 }
  ]
}
```

> **Note:** Selected date ranges must contain at least **60 trading days** of closing prices to construct the LSTM input tensor `(1, 60, 1)`.

</details>

---

## 🧠 Model & Methodology

### Network Architecture

Defined and trained in [`backend/notebooks/stock-market-analysis-prediction-using-lstm.ipynb`](backend/notebooks/stock-market-analysis-prediction-using-lstm.ipynb) using Keras/TensorFlow, then converted to ONNX for production:

| Layer | Type | Output Shape | Notes |
| :--- | :--- | :--- | :--- |
| Input | Sequence Tensor | `(batch, 60, 1)` | 60-day scaled closing price window (`float32`) |
| Layer 1 | `LSTM(128)` | `(batch, 60, 128)` | `return_sequences=True` |
| Layer 2 | `LSTM(64)` | `(batch, 64)` | `return_sequences=False` |
| Layer 3 | `Dense(25)` | `(batch, 25)` | Feature projection |
| Output | `Dense(1)` | `(batch, 1)` | Next-step normalized price prediction |

- **Optimizer & Loss**: `adam` / `mean_squared_error`
- **Scaling Strategy**: Uses the pre-fitted `backend/models/scaler.pkl` for `AAPL`; for all other equities and indices, dynamically fits a `MinMaxScaler(feature_range=(0, 1))` on the selected historical closing series to map relative price dynamics.
- **Autoregressive Horizon**: Multi-step projections append each predicted normalized price back into the rolling 60-day window for `N ∈ {7, 30, 90}` business days.
- **Evaluation Metrics**: Computed on the trailing 5% of the requested historical window (`training_data_len = ceil(N * 0.95)`):
  - **RMSE** (Root Mean Squared Error), **MAE** (Mean Absolute Error), **MAPE** (Mean Absolute Percentage Error), and **Accuracy** (`max(0, 100 - MAPE)`).

---

## ☁️ Deployment

This repository is pre-configured for **zero-config Vercel full-stack deployment**:

1. [`vercel.json`](vercel.json) routes all `/api/(.*)` traffic directly to the Python FastAPI entry point at [`backend/api/index.py`](backend/api/index.py).
2. `backend/requirements.txt` installs `onnxruntime` instead of full TensorFlow, keeping the Python serverless bundle lightweight and fast to cold-start.
3. Alternatively, deploy the frontend to Vercel and host `backend/Dockerfile` on any container platform (Render, Railway, Fly.io, AWS ECS) by pointing Next.js API rewrites to your backend URL.

```bash
# Deploy via Vercel CLI
npx vercel --prod
```

---

## ⚠️ Disclaimer

This application and its machine learning predictions are built strictly for **educational, research, and technical demonstration purposes**. Financial markets are inherently volatile and non-stationary; LSTM forecasts assume relative historical trend mapping and **do not constitute financial or investment advice**.

---

<div align="center">

Built by **[Nipun Namburi](https://github.com/nipunnamburi)**

</div>
