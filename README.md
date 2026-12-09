# 📈 QuantFluent: AI Trading Strategy Builder, Backtester & Optimizer

<div align="center">
  <img src="assets/banner.png" alt="QuantFluent Banner" width="100%" />
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Binance_Klines-F0B90B?style=for-the-badge&logo=binance&logoColor=black" alt="Binance API" />
  <img src="https://img.shields.io/badge/AI_Parser-Grok_xAI-000000?style=for-the-badge" alt="Grok xAI" />
</div>

<br />

> **No-Code Algorithmic Strategy Validation:** QuantFluent turns plain-English trading ideas into structured quantitative strategies with enforced risk guardrails (**Risk-Reward Ratio**, **ATR Stop-Loss Multiplier**, and **Risk per Trade**), executes backtests directly against live historical **Binance Klines** market data, and sweeps parameter combinations to optimize performance.

---

## 📖 Table of Contents

1. [Core Features](#-core-features)
2. [System Architecture & Tech Stack](#-system-architecture--tech-stack)
3. [Project Structure](#-project-structure)
4. [Prerequisites & Database Setup (Supabase)](#-prerequisites--database-setup-supabase)
5. [Step 1: Environment Configuration](#-step-1-environment-configuration)
6. [Step 2: Running Backend & Frontend](#-step-2-running-backend--frontend)
7. [API Endpoints & Test Suites](#-api-endpoints--test-suites)
8. [Contributors](#-contributors)

---

## 🚀 Core Features

* **Conversational Strategy Generation (`POST /api/parse-strategy`):** Powered by **Grok (`grok-2` via xAI API)** with an automatic deterministic regex fallback (`local_fallback_parse`), converting English prompts into structured strategy JSON with `EMA_CROSS`, `RSI`, or `ATR` indicators and mandatory risk parameters (`risk_reward_ratio`, `atr_sl_multiplier`, `risk_per_trade`).
* **Historical Binance Backtesting Engine (`POST /api/backtest`):** Fetches paginated OHLCV candles from Binance (`https://api.binance.com/api/v3/klines`) across `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, and `1d` timeframes, evaluates indicator triggers + ATR stop-loss / take-profit exits, and returns `win_rate`, `net_profit`, `max_drawdown`, `total_trades`, and full `trade_logs`.
* **Random-Search Parameter Optimizer (`POST /api/optimize`):** Sweeps indicator periods (`EMA_CROSS` fast/slow, `RSI`/`ATR` period), `risk_reward_ratio` (`1.0–5.0`), and `atr_sl_multiplier` (`1.0–4.0`), ranking candidate variations by `net_profit`, `win_rate`, or minimum `max_drawdown`.
* **Interactive React 19 + Framer Motion Portal:** Includes an animated landing page (`Landing.jsx`), a no-auth `/demo` mode (`ChatSystem.jsx`), Supabase authentication (`Auth.jsx`, `EmailAuth.jsx`, `AuthGuard.jsx`), and a saved history `Dashboard.jsx` for strategies, backtests, and optimization runs.

---

## 🏗️ System Architecture & Tech Stack

<div align="center">
  <img src="assets/architecture.png" alt="QuantFluent Architecture" width="100%" />
</div>

<br />

* **Frontend:** React 19, Vite 8, React Router DOM 7, Framer Motion, `@supabase/supabase-js`
* **Backend:** Python, FastAPI, Uvicorn, Pydantic v2, Pandas, NumPy, Requests
* **Market Data:** Binance Spot REST API (`/api/v3/klines`)
* **Database & Auth:** Supabase PostgreSQL with Row-Level Security (RLS) (`backend/supabase_schema.sql`)
* **AI Parsing:** xAI Grok API (`grok-2`) + local regex fallback

---

## 📂 Project Structure

```text
QuantFluent/
├── assets/
│   ├── banner.png                         # Repository hero visual
│   └── architecture.png                   # End-to-end backtesting & optimization architecture
├── backend/
│   ├── main.py                            # FastAPI server, Binance fetcher, indicators, backtester & optimizer
│   ├── supabase_schema.sql                # Postgres tables (users, strategies, backtests, optimizations) + RLS
│   └── tests/                             # 6 pytest test suites (API, backtest, reliability, metrics, optimize, E2E)
├── frontend/
│   ├── .env.example                       # Frontend env template
│   ├── package.json                       # React 19 + Vite scripts & dependencies
│   ├── vite.config.js
│   ├── src/
│   │   ├── App.jsx                        # Routes: /, /demo, /login, /dashboard, /chat
│   │   ├── components/                    # Landing, ChatSystem, Dashboard, Auth, AuthGuard, Navbar, Footer
│   │   └── services/                      # api.js, auth.js, grok.js
│   └── tests/                             # 6 frontend unit/component test files
├── plans/
│   └── quantfluent-trading-platform.md
├── PRD.md                                 # Product Requirements Document
├── PROJECT_MEMORY.md                      # Detailed system & flow documentation
└── .gitignore
```

---

## 🗄️ Prerequisites & Database Setup (Supabase)

1. Create a free project at [Supabase](https://supabase.com/).
2. Open the **SQL Editor** in your Supabase Dashboard and execute [`backend/supabase_schema.sql`](backend/supabase_schema.sql). This creates:
   * Tables: `public.users`, `public.strategies`, `public.backtests`, `public.optimizations`
   * Row-Level Security (RLS) policies scoped to `auth.uid()`
   * Auth trigger `on_auth_user_created` → `public.handle_new_user()`
3. Copy your **Project URL** and **`anon` public key** from **Settings → API**.
4. *(Optional)* Obtain an xAI Grok API key for `GROK_API_KEY` (if omitted, the backend seamlessly falls back to `local_fallback_parse`).

---

## ⚙️ Step 1: Environment Configuration

Clone the repository:

```bash
git clone https://github.com/ramulapentaramakotesh-stack/QuantFluent.git
cd QuantFluent
```

### Frontend Environment (`frontend/.env.local`)
Create `frontend/.env.local` based on [`frontend/.env.example`](frontend/.env.example):

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_GROK_API_KEY=your-optional-grok-key
VITE_API_URL=http://localhost:8000
```

### Backend Environment Variable
Export `GROK_API_KEY` in the shell running FastAPI (optional; falls back to regex parsing if unset):

```powershell
$env:GROK_API_KEY="your_xai_grok_key"   # Windows PowerShell
# export GROK_API_KEY="your_xai_grok_key" # macOS / Linux
```

---

## 🏃 Step 2: Running Backend & Frontend

### 🟢 Terminal 1: FastAPI Backtesting & Optimization Server
```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

pip install fastapi uvicorn pydantic pandas numpy requests
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 🟡 Terminal 2: React + Vite Frontend
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser (or visit `/demo` directly to test strategy generation and backtesting without logging in).

---

## 🧪 API Endpoints & Test Suites

### Backend REST Endpoints
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Returns service health & version (`1.0.0`) |
| `POST` | `/api/parse-strategy` | Parses natural language via Grok (`grok-2`) or `local_fallback_parse` |
| `POST` | `/api/backtest` | Executes historical strategy simulation on Binance Klines |
| `POST` | `/api/optimize` | Runs random-search parameter optimization ranked by target metric |

### Running Tests
```bash
# Backend pytest suite (from backend/)
pip install pytest httpx
pytest tests/
```

---

### 👨‍💻 Contributors

**Ramakotesh Ramulapenta** • [`@ramulapentaramakotesh-stack`](https://github.com/ramulapentaramakotesh-stack)

*Democratizing quantitative strategy validation and risk-managed backtesting.*
