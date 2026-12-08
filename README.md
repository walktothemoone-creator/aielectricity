# aielectricity

**Regional daily electricity demand forecasting agent**  
**행정구역별 일자별 전기수요 예측 에이전트**

Collects public data in real time, forecasts demand by region and day, and recommends operating strategies under uncertainty.  
공공데이터를 실시간으로 수집하여 행정구역별·일자별 전기수요를 예측하고, 불확실성 하에서 운영 전략을 제안합니다.

**Stack:** LangGraph · AutoGluon · Bayesian Expected Loss · Gemini

---

## Language / 언어

| Language | Guide |
|---|---|
| **English** | [README.en.md](./README.en.md) |
| **한국어** | [README.ko.md](./README.ko.md) |

> Choose a language above for the full documentation.  
> 위 링크에서 언어를 선택하면 전체 문서를 볼 수 있습니다.

---

## Quick Start / 빠른 시작

```bash
cd model
pip install -r requirements.txt
streamlit run ai_elec/ui/dashboard.py
```

Working directory / 실행 기준 디렉터리: **`model/`**

API keys go in repo-root `.env` or `model/.env` (gitignored; mock mode works without keys).  
API 키는 저장소 루트 `.env` 또는 `model/.env`에 둡니다 (gitignore · 없어도 mock 동작).

---

## Docs / 문서

| Doc | Description |
|---|---|
| [README.en.md](./README.en.md) | Full English guide |
| [README.ko.md](./README.ko.md) | 전체 한국어 가이드 |
| [decision_process.txt](./decision_process.txt) | Decision pipeline design / 의사결정 프로세스 |
| [model/ai_elec/api_info/API_LIST.md](./model/ai_elec/api_info/API_LIST.md) | Public data API list / 공공데이터 API |
| [model/config.py](./model/config.py) | Centralized `.env` loader / 환경변수 일괄 관리 |

---

## Repository Layout / 저장소 구조

```
aielectricity/
├── README.md          ← cover (this file) / 표지
├── README.en.md       ← English documentation
├── README.ko.md       ← 한국어 문서
├── .env               ← local secrets only (gitignored)
├── decision_process.txt
└── model/             ← ★ run commands from here
    ├── config.py
    ├── ai_elec/
    ├── test/
    └── predict_rnd/
```
