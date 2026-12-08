# Public Data API Approval & Integration / 공공데이터 API 승인·연동 정보

| # | Dataset / 데이터셋 | Provider / 제공기관 | Portal ID / 포털 ID | Role / 용도 | Notes / 비고 |
|---|---|---|---|---|---|
| 1 | Hourly national electricity demand / 시간별 전국 전력수요량 | KPX / 한국전력거래소 | 15065266 | Target demand history / 타깃(수요) 과거 시계열 | File→OpenAPI, MWh |
| 2 | Today power supply status / 오늘전력수급현황조회 | KPX / 한국전력거래소 | 15056879 | Real-time current / peak demand / 실시간 현재·최대예측수요 | MW, guide v1.6 |
| 3 | Regional electricity usage by sector / 지역별 용도별 전력사용량 | KEPCO / 한국전력공사 | 15031941 | Region × industry consumption / 행정구역×산업분류 소비 | Since 2006.1, file-based |
| 4 | Short-term forecast service 2.0 / 단기예보 조회서비스 2.0 | KMA / 기상청 | VilageFcstInfoService_2.0 | Weather (temp / precip / humidity) / 날씨(기온·강수·습도) | Grid nx,ny · 8×/day |
| 5 | Regional income (GRDP) / resident population / 지역소득(GRDP)·주민등록인구 | Statistics Korea KOSIS / 통계청 | (per table ID) | Industry scale · population slow features / 산업규모·인구 | KOSIS Open API |

---

## Approval Steps / 승인 절차 요약

**EN**
1. Sign in to [data.go.kr](https://www.data.go.kr) → request access for each API.
   - KMA short-term forecast: auto-approved (immediate); ~100k calls/day on production accounts.
   - KEPCO / KPX: approval may take up to 1 day.
2. Put the issued **general auth key (decoding)** into `.env` as `DATA_GO_KR_KEY` (alias: `DATA_GO_KR_SERVICE_KEY`).
3. Issue a separate KOSIS Open API key at [kosis.kr](https://kosis.kr) → `KOSIS_KEY`.
4. (Optional) Google AI Studio key → `GEMINI_API_KEY` (alias: `GOOGLE_API_KEY`).

**KO**
1. 공공데이터포털(data.go.kr) 로그인 → 각 API "활용신청".
   - 기상청 단기예보: 자동승인(즉시), 운영계정 일 10만 콜.
   - 한전/전력거래소: 승인까지 최대 1일 소요 가능.
2. 발급된 **일반 인증키(decoding)** 를 `.env` 의 `DATA_GO_KR_KEY` 에 입력.
3. KOSIS 는 별도 [kosis.kr](https://kosis.kr) Open API 키 발급 → `KOSIS_KEY`.
4. Gemini 는 Google AI Studio 키 → `GEMINI_API_KEY` (선택).

Keys are loaded by `model/config.py` (repo-root `.env`, then `model/.env`).  
키는 `model/config.py`가 로드합니다 (저장소 루트 `.env` → `model/.env`).

---

## Coordinate Mapping / 좌표 변환

**EN** KMA grids `(nx, ny)` are derived from lat/lon via Lambert Conformal Conic (LCC). This project pre-maps province-level grids in `config/settings.py:REGIONS`. Env vars live in `model/config.py`. For city/county expansion, add KMA grid mappings.

**KO** 기상청 격자 `(nx, ny)`는 위경도→격자 변환식(LCC)으로 산출합니다. 시·도 대표 격자는 `config/settings.py:REGIONS`에 사전 매핑되어 있습니다. 환경변수는 `model/config.py`에서 관리합니다. 시·군·구 확장 시 KMA 격자 변환표를 추가하면 됩니다.

---

## Fallback Policy / Fallback 정책

**EN** If a key is missing or a call fails, each collector switches to a deterministic mock so demos and offline runs stay reproducible (`base.BaseCollector.collect`).

**KO** 키 미입력 또는 호출 실패 시 각 collector는 결정론적 mock으로 자동 전환되어 데모/오프라인에서도 동일 결과가 재현됩니다 (`base.BaseCollector.collect`).
