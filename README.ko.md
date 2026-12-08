# aielectricity — 행정구역별 일자별 전기수요 예측 에이전트

[← 표지로](./README.md) · [English](./README.en.md)

공공데이터를 실시간으로 수집하여 행정구역별·일자별 전기수요를 예측하고, 불확실성 하에서 최적 운영 전략을 제안하는 하이브리드 AI 에이전트입니다.

**스택:** LangGraph · AutoGluon · Bayesian Expected Loss · Gemini

---

## 프로젝트 구조

```
aielectricity/                        ← 저장소 루트
├── README.md                         ← 언어 선택 표지
├── README.en.md
├── README.ko.md                      ← 이 파일
├── .env                              ← API 키 (로컬 전용, gitignore)
├── .gitignore
├── decision_process.txt              ← 의사결정 프로세스 문서
│
└── model/                            ← ★ 실행 기준 디렉터리
    ├── config.py                     ← 환경변수 일괄 관리
    ├── requirements.txt
    │
    ├── ai_elec/                      ← 메인 패키지
    │   ├── config/settings.py        # API URL, REGIONS
    │   ├── collectors/               # 전력거래소 / 기상청 / KOSIS
    │   ├── ml/predictor.py           # AutoGluon / 선형추세 예측
    │   ├── decision/bayesian.py      # Bayesian Expected Loss
    │   ├── agent/                    # LangGraph 파이프라인
    │   ├── cli/                      # 자연어 CLI
    │   ├── services/
    │   ├── ui/dashboard.py           # Streamlit 대시보드 (3탭)
    │   ├── tests/
    │   └── api_info/API_LIST.md
    │
    ├── test/                         ← 검증 러너
    │   ├── run_all.py
    │   ├── run_api_test.py
    │   └── run_predict_test.py
    │
    └── predict_rnd/                  ← 예측 정확도 실험
        ├── data_generator.py
        ├── models.py
        ├── backtest.py
        ├── run_experiment.py
        └── results/
```

> **실행 기준 디렉터리:** `model/`  
> 아래 모든 `pip`, `streamlit`, `python3 -m` 명령어는 이 디렉터리에서 실행합니다.

```bash
cd model
```

---

## 빠른 시작

```bash
# 1. 패키지 설치
cd model
pip install -r requirements.txt

# 2. API 키 설정 (없어도 mock 모드로 동작)
# 저장소 루트 .env 또는 model/.env 에 키 입력
# 변수명은 model/config.py 참고

# 3. 대시보드 실행
streamlit run ai_elec/ui/dashboard.py

# 4. CLI (자연어)
python3 -m ai_elec.cli.main "대구지역 3개월간 수요추세 및 7월 수요예측을 조사해줘"
```

### 환경 변수

`model/config.py`에서 일괄 관리합니다 (저장소 루트 `.env` → `model/.env` 순으로 로드).

| 변수 | 설명 |
|---|---|
| `DATA_GO_KR_KEY` | 공공데이터포털 인증키 (전력거래소·기상청) |
| `KMA_KEY` | 기상청 키 (미입력 시 `DATA_GO_KR_KEY` 재사용) |
| `KOSIS_KEY` | 통계청 KOSIS 인증키 |
| `GEMINI_API_KEY` | Gemini API 키 (없으면 규칙기반 fallback) |

별칭: `DATA_GO_KR_SERVICE_KEY`, `GOOGLE_API_KEY`

---

## 실행 방법

### 대시보드 (Streamlit)

```bash
streamlit run ai_elec/ui/dashboard.py
```

탭 구성:
- **지역 예측** — 지역·기간 선택 → 수요 예측 + 의사결정 + 전략
- **자연어 조회** — 쿼리 입력 → 추세 + 예측 + Bayesian 결정
- **정확도 실험** — Rolling-origin 백테스트 → 모델별 정확도 비교

### CLI (자연어)

```bash
python3 -m ai_elec.cli.main "대구지역 3개월간 수요추세 및 7월 수요예측을 조사해줘"
python3 -m ai_elec.cli.main --region 대구광역시 --trend-months 3 --forecast-month 7
python3 -m ai_elec.cli.main --region 서울특별시 --forecast-days 14
python3 -m ai_elec.cli.main --list-regions
```

---

## 검증 실행 가이드

### 통합 검증 (권장)

| 파일 | 명령 | 범위 |
|---|---|---|
| `test/run_all.py` | `python3 -m test.run_all` | API + 예측 |
| `test/run_api_test.py` | `python3 -m test.run_api_test` | API만 |
| `test/run_predict_test.py` | `python3 -m test.run_predict_test` | 예측만 |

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

`run_all` 출력: PART A (API) → PART B (예측) → 종합 결과 (`N/N 섹션 통과`).

---

### ① 공공데이터 API 연동 검증

| | |
|---|---|
| **파일** | `ai_elec/tests/test_api_verify.py` |
| **목적** | 기상청·전력거래소·KOSIS 응답 및 데이터 구조 정합성 확인 |

```bash
python3 -m ai_elec.tests.test_api_verify
python3 -m ai_elec.tests.test_api_verify --region 대구광역시 --days 5
```

| # | 검증 항목 | 통과 기준 |
|---|---|---|
| 1 | 설정 | API 키 존재, `REGIONS` 17개 등록 |
| 2 | 전력거래소 | HTTP 200, `history` ≥ 1, `0 < region_share ≤ 1` |
| 3 | 기상청 | HTTP 200, records 수 = 요청 일수, `-40 ≤ temp_avg ≤ 45°C` |
| 4 | KOSIS | HTTP 200, `population_k > 0`, `grdp_trillion > 0` |
| 5 | 통합 | collector 출력 → `predict_node` 입력 포맷, 날짜 `YYYYMMDD` |

결과 표시: `[PASS]` · `[FAIL]` · `[SKIP]` (키 없으면 mock 구조 검증만)

---

### ② 예측 파이프라인 검증

| | |
|---|---|
| **파일** | `ai_elec/tests/test_predict_verify.py` |
| **목적** | `predictor` · `predict_node` · `predict_rnd` 백테스트 검증 |

```bash
python3 -m ai_elec.tests.test_predict_verify
python3 -m ai_elec.tests.test_predict_verify --region 경기도 --horizon 5
python3 -m ai_elec.tests.test_predict_verify --real --backtest
python3 -m ai_elec.tests.test_predict_verify --all-regions
```

| # | 섹션 | 내용 |
|---|---|---|
| 1 | module | `Forecast` 구조, AutoGluon 설치 여부 |
| 2 | build_frame | 피처 테이블 (dow, temp, grdp 등) |
| 3 | predict_mock | mock 수집 데이터로 `predict()` |
| 4 | predict_real | 실제 API 수집 후 예측 (`--real`) |
| 5 | predict_node | LangGraph `predict_node` 통합 |
| 6 | backtest | `predict_rnd` 합성 백테스트 (`--backtest`) |

---

### ③ 예측 정확도 실험 (`predict_rnd`)

| | |
|---|---|
| **파일** | `predict_rnd/run_experiment.py` |
| **목적** | 2025년 학습 → 2026년 1~5월 월별 총수요 정확도 측정 |
| **방법** | Rolling-origin 백테스트 (목표월 직전까지 학습, 해당 월 전체 예측) |

```bash
python3 -m predict_rnd.run_experiment
python3 -m predict_rnd.run_experiment --region 경기도
python3 -m predict_rnd.run_experiment --region 대구광역시 --save-csv
```

**실험 설계**

| 항목 | 내용 |
|---|---|
| 학습 기간 | 2025-01-01 ~ 목표월 직전 (rolling) |
| 검증 기간 | 2026년 1월 ~ 5월 (5개월) |
| 예측 단위 | 일별 예측 후 월별 합산 |
| 기준일 | 2026-06-21 고정 (재현성) |

**비교 모델**

| 모델 | 설명 | 필요 |
|---|---|---|
| 단순선형추세 | 시계열 인덱스 OLS + 기온·요일 보정 | 표준 라이브러리 |
| 피처OLS회귀 | 요일·계절·냉난방부하 등 10개 피처 OLS | numpy |
| AutoGluon | TabularPredictor (`medium_quality`, 60초) | autogluon.tabular |

**정확도 지표** (월별 총수요 MWh)

| 지표 | 산출식 | 목표 |
|---|---|---|
| **정확도(%)** | `100 - MAPE` | **≥ 90%** |
| **MAPE(%)** | `\|예측 − 실제\| / 실제 × 100` | ≤ 10% |
| **일별 MAPE(%)** | 일별 절대오차율 평균 | 참고 |
| **RMSE (MWh)** | 일별 잔차 제곱평균 제곱근 | 작을수록 좋음 |
| **R²** | 일별 결정계수 | 1에 가까울수록 좋음 |

**실측 결과 (대구광역시, 2026-06-21)**

| 모델 | 평균 정확도 | 평균 MAPE | 1월 | 2월 | 3월 | 4월 | 5월 |
|---|---|---|---|---|---|---|---|
| AutoGluon | **99.64%** | 0.36% | 99.58% | 99.81% | 99.82% | 99.52% | 99.46% |
| 피처OLS회귀 | **99.61%** | 0.39% | 99.76% | 99.65% | 99.41% | 99.91% | 99.32% |
| 단순선형추세 | 92.20% | 7.80% | 86.11% | 91.80% | 96.22% | 92.70% | 94.14% |

> 세 모델 모두 목표 정확도(90%) 달성. AutoGluon과 피처OLS는 월 합계 오차 1% 미만으로 사실상 동등.

---

### ④ E2E 파이프라인 검증

```bash
python3 -m ai_elec.tests.test_e2e
```

서울·울산·제주 3개 시나리오로 `collect → predict → decision → strategy → report` 전체 파이프라인을 검증합니다.

---

## 공공데이터 API

| 용도 | 서비스 | 기관 |
|---|---|---|
| 전력수요(타깃) | 시간별 전국 전력수요량 (15065266) | 전력거래소 |
| 오늘수급 | 오늘전력수급현황조회 (15056879) | 전력거래소 |
| 날씨 | 단기예보 (VilageFcstInfoService_2.0) | 기상청 |
| 인구 | 주민등록인구 (KOSIS DT_1B04005N) | 통계청 |
| GRDP | 지역내총생산 (KOSIS) | 통계청 |

> API 키가 없거나 호출이 실패하면 각 collector가 결정론적 mock 데이터로 자동 전환합니다. 오프라인에서도 전체 파이프라인이 재현됩니다.

---

## 설계 원칙

1. **관심사 분리** — 수집 / 예측 / 결정 / 전략 / 리포트를 각각 독립 LangGraph 노드로 분리
2. **Graceful degradation** — API·모델·LLM 중 하나가 실패해도 파이프라인 유지
3. **실시간 공공데이터 우선** — 별도 DW 없이 직접 호출 + TTL 300초 캐시
4. **불확실성 보존** — 예측 95% CI와 Bayesian 사후확률을 최종 결정까지 유지

---

## Git 안전

```bash
./git-safe.sh
./git-safe.sh --fix --push
```

`.env`는 gitignore 대상이며 commit/push되지 않습니다.

---

[← 표지](./README.md) · [English README](./README.en.md)
