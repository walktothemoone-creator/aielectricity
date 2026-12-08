# aielectricity — Regional Daily Electricity Demand Forecasting Agent

**EN** Hybrid AI agent that collects public data in real time, forecasts electricity demand by administrative region and day, and recommends operating strategies under uncertainty.

**KO** 공공데이터를 실시간으로 수집하여 행정구역별·일자별 전기수요를 예측하고, 불확실성 하에서 최적 운영 전략을 제안하는 하이브리드 AI 에이전트입니다.

**Stack:** LangGraph · AutoGluon · Bayesian Expected Loss · Gemini

---

## Project Structure / 프로젝트 구조

```
aielectricity/                        ← repository root / 저장소 루트
├── README.md
├── .env                              ← API keys (local only, gitignored) / API 키 (로컬 전용)
├── .gitignore
├── decision_process.txt              ← decision-process design notes / 의사결정 프로세스 문서
│
└── model/                            ← ★ working directory / 실행 기준 디렉터리
    ├── config.py                     ← centralized .env loader / 환경변수 일괄 관리
    ├── requirements.txt
    │
    ├── ai_elec/                      ← main package / 메인 패키지
    │   ├── config/
    │   │   └── settings.py           # API URLs, REGIONS
    │   ├── collectors/
    │   │   ├── base.py               # HTTP client + TTL cache + fallback
    │   │   ├── power.py              # KPX (Korea Power Exchange)
    │   │   ├── weather.py            # KMA (Korea Meteorological Administration)
    │   │   └── industry.py           # KOSIS (Statistics Korea)
    │   ├── ml/
    │   │   └── predictor.py          # AutoGluon / linear-trend forecast
    │   ├── decision/
    │   │   └── bayesian.py           # Bayesian Expected Loss
    │   ├── agent/
    │   │   ├── graph.py              # LangGraph pipeline
    │   │   ├── nodes.py              # collect / predict / decision / strategy / report
    │   │   └── state.py              # ElecState TypedDict
    │   ├── cli/
    │   │   ├── main.py               # CLI entrypoint
    │   │   ├── query_parser.py       # natural-language query parser
    │   │   └── trend_analyzer.py     # monthly trend + ASCII chart
    │   ├── services/
    │   │   └── agent_service.py      # ElecAgentService
    │   ├── ui/
    │   │   └── dashboard.py          # Streamlit dashboard (3 tabs)
    │   ├── tests/
    │   │   ├── test_e2e.py           # end-to-end pipeline tests
    │   │   ├── test_api_verify.py    # public-data API verification
    │   │   └── test_predict_verify.py# prediction pipeline verification
    │   └── api_info/
    │       └── API_LIST.md
    │
    ├── test/                         ← ★ verification runners / 검증 러너
    │   ├── run_all.py                # API + predict in one run
    │   ├── run_api_test.py           # API verification only
    │   └── run_predict_test.py       # predict verification only
    │
    └── predict_rnd/                  ← accuracy experiments / 예측 정확도 실험
        ├── data_generator.py         # synthetic time-series generator
        ├── models.py                 # linear / feature OLS / AutoGluon
        ├── backtest.py               # rolling-origin backtest engine
        ├── run_experiment.py         # experiment runner
        └── results/                  # CSV outputs
```

> **Working directory / 실행 기준 디렉터리:** `model/`  
> Run all `pip`, `streamlit`, and `python3 -m` commands from this directory.  
> 아래 모든 명령어는 이 디렉터리에서 실행합니다.

```bash
cd model
```

---

## Quick Start / 빠른 시작

```bash
# 1. Install dependencies / 패키지 설치
cd model
pip install -r requirements.txt

# 2. Configure API keys / API 키 설정
# Put keys in repo-root .env or model/.env (optional; mock mode works without keys)
# 저장소 루트 .env 또는 model/.env 에 키 입력 (없어도 mock 모드로 동작)
# See model/config.py for variable names / 변수명은 model/config.py 참고

# 3. Launch dashboard / 대시보드 실행
streamlit run ai_elec/ui/dashboard.py

# 4. CLI (natural language) / CLI (자연어)
python3 -m ai_elec.cli.main "대구지역 3개월간 수요추세 및 7월 수요예측을 조사해줘"
```

### Environment Variables / 환경 변수

Managed by `model/config.py` (loads `.env` from repo root, then `model/`).  
`model/config.py`에서 일괄 관리합니다 (저장소 루트 `.env` → `model/.env` 순으로 로드).

| Variable / 변수 | Description / 설명 |
|---|---|
| `DATA_GO_KR_KEY` | data.go.kr service key (KPX / KMA) / 공공데이터포털 인증키 |
| `KMA_KEY` | KMA key (falls back to `DATA_GO_KR_KEY`) / 기상청 키 (미입력 시 DATA_GO_KR_KEY 재사용) |
| `KOSIS_KEY` | Statistics Korea KOSIS key / 통계청 KOSIS 인증키 |
| `GEMINI_API_KEY` | Gemini API key (rule-based fallback if missing) / Gemini 키 (없으면 규칙기반 fallback) |

Aliases / 별칭: `DATA_GO_KR_SERVICE_KEY`, `GOOGLE_API_KEY`

---

## How to Run / 실행 방법

### Dashboard (Streamlit) / 대시보드

```bash
streamlit run ai_elec/ui/dashboard.py
```

Tabs / 탭 구성:
- **Regional Forecast / 지역 예측** — select region & horizon → forecast + decision + strategy
- **Natural Language / 자연어 조회** — query → trend + forecast + Bayesian decision
- **Accuracy Experiment / 정확도 실험** — rolling-origin backtest → model comparison

### CLI (Natural Language) / CLI (자연어)

```bash
# Natural-language query / 자연어 쿼리
python3 -m ai_elec.cli.main "대구지역 3개월간 수요추세 및 7월 수요예측을 조사해줘"

# Explicit options / 옵션 직접 지정
python3 -m ai_elec.cli.main --region 대구광역시 --trend-months 3 --forecast-month 7

# Short-horizon forecast / 단기 예측
python3 -m ai_elec.cli.main --region 서울특별시 --forecast-days 14

# List supported regions / 지원 지역 목록
python3 -m ai_elec.cli.main --list-regions
```

---

## Verification Guide / 검증 실행 가이드

### Integrated Runner (Recommended) / 통합 검증 (권장)

| File / 파일 | Command / 명령 | Scope / 범위 |
|---|---|---|
| `test/run_all.py` | `python3 -m test.run_all` | API + predict |
| `test/run_api_test.py` | `python3 -m test.run_api_test` | API only / API만 |
| `test/run_predict_test.py` | `python3 -m test.run_predict_test` | Predict only / 예측만 |

```bash
cd model

# API + predict (+ backtest)
python3 -m test.run_all
python3 -m test.run_all --region 경기도 --horizon 5
python3 -m test.run_all --real           # real API collect → predict / 실제 API 후 예측
python3 -m test.run_all --skip-backtest  # skip backtest / 백테스트 생략

# API only
python3 -m test.run_api_test
python3 -m test.run_api_test --region 경기도 --days 5

# Predict only
python3 -m test.run_predict_test
python3 -m test.run_predict_test --region 경기도 --horizon 5
python3 -m test.run_predict_test --real --skip-backtest
```

**EN** `run_all` prints: PART A (API) → PART B (predict) → summary (`N/N sections passed`).  
**KO** `run_all` 출력: PART A (API) → PART B (예측) → 종합 결과 (`N/N 섹션 통과`).

---

### 1) Public Data API Verification / 공공데이터 API 연동 검증

| | |
|---|---|
| **File / 파일** | `ai_elec/tests/test_api_verify.py` |
| **Purpose / 목적** | Validate KMA · KPX · KOSIS responses and schema / 기상청·전력거래소·KOSIS 응답·구조 확인 |

```bash
python3 -m ai_elec.tests.test_api_verify
python3 -m ai_elec.tests.test_api_verify --region 대구광역시 --days 5
```

| # | Check / 검증 항목 | Pass criteria / 통과 기준 |
|---|---|---|
| 1 | Settings / 설정 | API keys present, 17 `REGIONS` registered |
| 2 | KPX Power / 전력거래소 | HTTP 200, `history` ≥ 1, `0 < region_share ≤ 1` |
| 3 | KMA Weather / 기상청 | HTTP 200, record count = requested days, `-40 ≤ temp_avg ≤ 45°C` |
| 4 | KOSIS | HTTP 200, `population_k > 0`, `grdp_trillion > 0` |
| 5 | Integration / 통합 | collector outputs match `predict_node` input, dates `YYYYMMDD` |

Result tags / 결과 표시: `[PASS]` · `[FAIL]` · `[SKIP]` (no key → mock structure check only)

---

### 2) Prediction Pipeline Verification / 예측 파이프라인 검증

| | |
|---|---|
| **File / 파일** | `ai_elec/tests/test_predict_verify.py` |
| **Purpose / 목적** | Verify `predictor`, `predict_node`, and `predict_rnd` backtest |

```bash
python3 -m ai_elec.tests.test_predict_verify
python3 -m ai_elec.tests.test_predict_verify --region 경기도 --horizon 5
python3 -m ai_elec.tests.test_predict_verify --real --backtest
python3 -m ai_elec.tests.test_predict_verify --all-regions
```

| # | Section / 섹션 | Content / 내용 |
|---|---|---|
| 1 | module | `Forecast` schema, AutoGluon availability |
| 2 | build_frame | feature table (dow, temp, grdp, …) |
| 3 | predict_mock | `predict()` on mock collectors |
| 4 | predict_real | real API collect → predict (`--real`) |
| 5 | predict_node | LangGraph `predict_node` integration |
| 6 | backtest | `predict_rnd` synthetic backtest (`--backtest`) |

---

### 3) Forecast Accuracy Experiment (`predict_rnd`) / 예측 정확도 실험

| | |
|---|---|
| **File / 파일** | `predict_rnd/run_experiment.py` |
| **Purpose / 목적** | Train on 2025 data → measure Jan–May 2026 monthly total accuracy |
| **Method / 방법** | Rolling-origin backtest (train until month start, forecast full month) |

```bash
python3 -m predict_rnd.run_experiment
python3 -m predict_rnd.run_experiment --region 경기도
python3 -m predict_rnd.run_experiment --region 대구광역시 --save-csv
```

**Experiment design / 실험 설계**

| Item / 항목 | Value / 내용 |
|---|---|
| Train window / 학습 기간 | 2025-01-01 → day before target month (rolling) |
| Eval window / 검증 기간 | 2026-01 ~ 2026-05 (5 months) |
| Unit / 예측 단위 | daily forecast → monthly sum |
| Reference date / 기준일 | 2026-06-21 (fixed for reproducibility) |

**Models / 비교 모델**

| Model / 모델 | Description / 설명 | Requires / 필요 |
|---|---|---|
| Linear trend / 단순선형추세 | Index OLS + temp/weekday adjustment | stdlib |
| Feature OLS / 피처OLS회귀 | 10 features (weekday, season, cooling/heating, …) | numpy |
| AutoGluon | TabularPredictor (`medium_quality`, 60s) | autogluon.tabular |

**Metrics / 정확도 지표** (monthly total MWh)

| Metric / 지표 | Formula / 산출식 | Target / 목표 |
|---|---|---|
| **Accuracy (%) / 정확도** | `100 - MAPE` | **≥ 90%** |
| **MAPE (%)** | `\|pred − actual\| / actual × 100` | ≤ 10% |
| **Daily MAPE (%) / 일별 MAPE** | mean daily absolute % error | reference |
| **RMSE (MWh)** | root mean squared daily residual | lower better |
| **R²** | daily coefficient of determination | closer to 1 |

**Measured results (Daegu, 2026-06-21) / 실측 결과 (대구광역시)**

| Model | Avg Acc. | Avg MAPE | Jan | Feb | Mar | Apr | May |
|---|---|---|---|---|---|---|---|
| AutoGluon | **99.64%** | 0.36% | 99.58% | 99.81% | 99.82% | 99.52% | 99.46% |
| Feature OLS | **99.61%** | 0.39% | 99.76% | 99.65% | 99.41% | 99.91% | 99.32% |
| Linear trend | 92.20% | 7.80% | 86.11% | 91.80% | 96.22% | 92.70% | 94.14% |

> All three models meet the 90% accuracy target. AutoGluon and Feature OLS are nearly equivalent (&lt;1% monthly error).  
> 세 모델 모두 목표 정확도(90%) 달성. AutoGluon과 피처OLS는 월 합계 오차 1% 미만으로 사실상 동등.

---

### 4) End-to-End Pipeline / E2E 파이프라인 검증

```bash
python3 -m ai_elec.tests.test_e2e
```

**EN** Runs Seoul / Ulsan / Jeju scenarios through `collect → predict → decision → strategy → report`.  
**KO** 서울·울산·제주 3개 시나리오로 전체 파이프라인을 검증합니다.

---

## Public Data APIs / 공공데이터 API

| Role / 용도 | Service / 서비스 | Provider / 기관 |
|---|---|---|
| Demand target / 전력수요(타깃) | Hourly national demand (15065266) / 시간별 전국 전력수요량 | KPX / 전력거래소 |
| Today supply / 오늘수급 | Today power supply status (15056879) / 오늘전력수급현황조회 | KPX / 전력거래소 |
| Weather / 날씨 | Short-term forecast (VilageFcstInfoService_2.0) / 단기예보 | KMA / 기상청 |
| Population / 인구 | Resident registration (KOSIS DT_1B04005N) / 주민등록인구 | Statistics Korea / 통계청 |
| GRDP | Regional GDP (KOSIS) / 지역내총생산 | Statistics Korea / 통계청 |

> **EN** Missing keys or failed calls fall back to deterministic mock data so the full pipeline remains reproducible offline.  
> **KO** API 키가 없거나 호출이 실패하면 각 collector가 결정론적 mock 데이터로 자동 전환합니다. 오프라인에서도 전체 파이프라인이 재현됩니다.

---

## Design Principles / 설계 원칙

1. **Separation of concerns / 관심사 분리** — collect / predict / decide / strategy / report as independent LangGraph nodes  
2. **Graceful degradation** — pipeline continues if API, model, or LLM fails / API·모델·LLM 실패해도 파이프라인 유지  
3. **Public data first / 실시간 공공데이터 우선** — direct API calls + 300s TTL cache (no separate DW)  
4. **Preserve uncertainty / 불확실성 보존** — 95% CI and Bayesian posteriors carried through to the final decision  

---

## Git Safety / Git 안전

```bash
# Pre-push check (.env ignore, cursoragent co-author, sync) / push 전 점검
./git-safe.sh
./git-safe.sh --fix --push
```

**EN** `.env` is gitignored and must never be committed.  
**KO** `.env`는 gitignore 대상이며 commit/push되지 않습니다.
