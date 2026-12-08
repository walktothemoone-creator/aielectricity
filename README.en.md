# aielectricity — Regional Daily Electricity Demand Forecasting Agent

[← Back to cover](./README.md) · [한국어](./README.ko.md)

Hybrid AI agent that collects public data in real time, forecasts electricity demand by administrative region and day, and recommends operating strategies under uncertainty.

**Stack:** LangGraph · AutoGluon · Bayesian Expected Loss · Gemini

---

## Project Structure

```
aielectricity/                        ← repository root
├── README.md                         ← language cover
├── README.en.md                      ← this file
├── README.ko.md
├── .env                              ← API keys (local only, gitignored)
├── .gitignore
├── decision_process.txt              ← decision-process design notes
│
└── model/                            ← ★ working directory
    ├── config.py                     ← centralized .env loader
    ├── requirements.txt
    │
    ├── ai_elec/                      ← main package
    │   ├── config/settings.py        # API URLs, REGIONS
    │   ├── collectors/               # KPX / KMA / KOSIS
    │   ├── ml/predictor.py           # AutoGluon / linear-trend forecast
    │   ├── decision/bayesian.py      # Bayesian Expected Loss
    │   ├── agent/                    # LangGraph pipeline
    │   ├── cli/                      # natural-language CLI
    │   ├── services/
    │   ├── ui/dashboard.py           # Streamlit (3 tabs)
    │   ├── tests/
    │   └── api_info/API_LIST.md
    │
    ├── test/                         ← verification runners
    │   ├── run_all.py
    │   ├── run_api_test.py
    │   └── run_predict_test.py
    │
    └── predict_rnd/                  ← accuracy experiments
        ├── data_generator.py
        ├── models.py
        ├── backtest.py
        ├── run_experiment.py
        └── results/
```

> **Working directory:** `model/`  
> Run all `pip`, `streamlit`, and `python3 -m` commands from this directory.

```bash
cd model
```

---

## Quick Start

```bash
# 1. Install dependencies
cd model
pip install -r requirements.txt

# 2. Configure API keys (optional; mock mode works without keys)
# Put keys in repo-root .env or model/.env
# See model/config.py for variable names

# 3. Launch dashboard
streamlit run ai_elec/ui/dashboard.py

# 4. CLI (natural language)
python3 -m ai_elec.cli.main "대구지역 3개월간 수요추세 및 7월 수요예측을 조사해줘"
```

### Environment Variables

Managed by `model/config.py` (loads `.env` from repo root, then `model/`).

| Variable | Description |
|---|---|
| `DATA_GO_KR_KEY` | data.go.kr service key (KPX / KMA) |
| `KMA_KEY` | KMA key (falls back to `DATA_GO_KR_KEY`) |
| `KOSIS_KEY` | Statistics Korea KOSIS key |
| `GEMINI_API_KEY` | Gemini API key (rule-based fallback if missing) |

Aliases: `DATA_GO_KR_SERVICE_KEY`, `GOOGLE_API_KEY`

---

## How to Run

### Dashboard (Streamlit)

```bash
streamlit run ai_elec/ui/dashboard.py
```

Tabs:
- **Regional Forecast** — select region & horizon → forecast + decision + strategy
- **Natural Language** — query → trend + forecast + Bayesian decision
- **Accuracy Experiment** — rolling-origin backtest → model comparison

### CLI (Natural Language)

```bash
python3 -m ai_elec.cli.main "대구지역 3개월간 수요추세 및 7월 수요예측을 조사해줘"
python3 -m ai_elec.cli.main --region 대구광역시 --trend-months 3 --forecast-month 7
python3 -m ai_elec.cli.main --region 서울특별시 --forecast-days 14
python3 -m ai_elec.cli.main --list-regions
```

---

## Verification Guide

### Integrated Runner (Recommended)

| File | Command | Scope |
|---|---|---|
| `test/run_all.py` | `python3 -m test.run_all` | API + predict |
| `test/run_api_test.py` | `python3 -m test.run_api_test` | API only |
| `test/run_predict_test.py` | `python3 -m test.run_predict_test` | Predict only |

```bash
cd model

python3 -m test.run_all
python3 -m test.run_all --region 경기도 --horizon 5
python3 -m test.run_all --real
python3 -m test.run_all --skip-backtest

python3 -m test.run_api_test
python3 -m test.run_api_test --region 경기도 --days 5

python3 -m test.run_predict_test
python3 -m test.run_predict_test --region 경기도 --horizon 5
python3 -m test.run_predict_test --real --skip-backtest
```

`run_all` prints: PART A (API) → PART B (predict) → summary (`N/N sections passed`).

---

### 1) Public Data API Verification

| | |
|---|---|
| **File** | `ai_elec/tests/test_api_verify.py` |
| **Purpose** | Validate KMA · KPX · KOSIS responses and schema |

```bash
python3 -m ai_elec.tests.test_api_verify
python3 -m ai_elec.tests.test_api_verify --region 대구광역시 --days 5
```

| # | Check | Pass criteria |
|---|---|---|
| 1 | Settings | API keys present, 17 `REGIONS` registered |
| 2 | KPX Power | HTTP 200, `history` ≥ 1, `0 < region_share ≤ 1` |
| 3 | KMA Weather | HTTP 200, record count = requested days, `-40 ≤ temp_avg ≤ 45°C` |
| 4 | KOSIS | HTTP 200, `population_k > 0`, `grdp_trillion > 0` |
| 5 | Integration | collector outputs match `predict_node` input, dates `YYYYMMDD` |

Result tags: `[PASS]` · `[FAIL]` · `[SKIP]` (no key → mock structure check only)

---

### 2) Prediction Pipeline Verification

| | |
|---|---|
| **File** | `ai_elec/tests/test_predict_verify.py` |
| **Purpose** | Verify `predictor`, `predict_node`, and `predict_rnd` backtest |

```bash
python3 -m ai_elec.tests.test_predict_verify
python3 -m ai_elec.tests.test_predict_verify --region 경기도 --horizon 5
python3 -m ai_elec.tests.test_predict_verify --real --backtest
python3 -m ai_elec.tests.test_predict_verify --all-regions
```

| # | Section | Content |
|---|---|---|
| 1 | module | `Forecast` schema, AutoGluon availability |
| 2 | build_frame | feature table (dow, temp, grdp, …) |
| 3 | predict_mock | `predict()` on mock collectors |
| 4 | predict_real | real API collect → predict (`--real`) |
| 5 | predict_node | LangGraph `predict_node` integration |
| 6 | backtest | `predict_rnd` synthetic backtest (`--backtest`) |

---

### 3) Forecast Accuracy Experiment (`predict_rnd`)

| | |
|---|---|
| **File** | `predict_rnd/run_experiment.py` |
| **Purpose** | Train on 2025 data → measure Jan–May 2026 monthly total accuracy |
| **Method** | Rolling-origin backtest (train until month start, forecast full month) |

```bash
python3 -m predict_rnd.run_experiment
python3 -m predict_rnd.run_experiment --region 경기도
python3 -m predict_rnd.run_experiment --region 대구광역시 --save-csv
```

**Experiment design**

| Item | Value |
|---|---|
| Train window | 2025-01-01 → day before target month (rolling) |
| Eval window | 2026-01 ~ 2026-05 (5 months) |
| Unit | daily forecast → monthly sum |
| Reference date | 2026-06-21 (fixed for reproducibility) |

**Models**

| Model | Description | Requires |
|---|---|---|
| Linear trend | Index OLS + temp/weekday adjustment | stdlib |
| Feature OLS | 10 features (weekday, season, cooling/heating, …) | numpy |
| AutoGluon | TabularPredictor (`medium_quality`, 60s) | autogluon.tabular |

**Metrics** (monthly total MWh)

| Metric | Formula | Target |
|---|---|---|
| **Accuracy (%)** | `100 - MAPE` | **≥ 90%** |
| **MAPE (%)** | `\|pred − actual\| / actual × 100` | ≤ 10% |
| **Daily MAPE (%)** | mean daily absolute % error | reference |
| **RMSE (MWh)** | root mean squared daily residual | lower better |
| **R²** | daily coefficient of determination | closer to 1 |

**Measured results (Daegu, 2026-06-21)**

| Model | Avg Acc. | Avg MAPE | Jan | Feb | Mar | Apr | May |
|---|---|---|---|---|---|---|---|
| AutoGluon | **99.64%** | 0.36% | 99.58% | 99.81% | 99.82% | 99.52% | 99.46% |
| Feature OLS | **99.61%** | 0.39% | 99.76% | 99.65% | 99.41% | 99.91% | 99.32% |
| Linear trend | 92.20% | 7.80% | 86.11% | 91.80% | 96.22% | 92.70% | 94.14% |

> All three models meet the 90% accuracy target. AutoGluon and Feature OLS are nearly equivalent (&lt;1% monthly error).

---

### 4) End-to-End Pipeline

```bash
python3 -m ai_elec.tests.test_e2e
```

Runs Seoul / Ulsan / Jeju scenarios through `collect → predict → decision → strategy → report`.

---

## Public Data APIs

| Role | Service | Provider |
|---|---|---|
| Demand target | Hourly national demand (15065266) | KPX |
| Today supply | Today power supply status (15056879) | KPX |
| Weather | Short-term forecast (VilageFcstInfoService_2.0) | KMA |
| Population | Resident registration (KOSIS DT_1B04005N) | Statistics Korea |
| GRDP | Regional GDP (KOSIS) | Statistics Korea |

> Missing keys or failed calls fall back to deterministic mock data so the full pipeline remains reproducible offline.

---

## Design Principles

1. **Separation of concerns** — collect / predict / decide / strategy / report as independent LangGraph nodes
2. **Graceful degradation** — pipeline continues if API, model, or LLM fails
3. **Public data first** — direct API calls + 300s TTL cache (no separate DW)
4. **Preserve uncertainty** — 95% CI and Bayesian posteriors carried through to the final decision

---

## Git Safety

```bash
./git-safe.sh
./git-safe.sh --fix --push
```

`.env` is gitignored and must never be committed.

---

[← Cover](./README.md) · [한국어 README](./README.ko.md)
