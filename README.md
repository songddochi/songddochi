<div align="center">

# Suhyun Song (송수현)

**Data Engineer · Financial Data Pipelines & Analytics**

*Building reproducible data architectures, Point-in-Time financial pipelines, and decision-ready analytics.*

[![Email](https://img.shields.io/badge/Email-shyun3111%40gmail.com-0064FF?style=flat-square&logo=gmail&logoColor=white)](mailto:shyun3111@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-songddochi-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/songddochi)

</div>

---

## Engineering Focus

산업공학(Industrial & Management Engineering) 기반의 정량적 문제 해결력과 금융권 실무 경험을 바탕으로, **데이터 정합성(Data Integrity)과 재현 가능성(Reproducibility)을 최우선으로 하는 데이터 파이프라인**을 설계합니다.

- **Point-in-Time Financial Pipelines**: 주식분할 보정(Adjusted Price/Volume), 재무제표 우선순위 선택, `+1Q` 시점 정렬을 통한 미래정보 누수(Data Leakage) 차단
- **Relational Data Modeling & SQL**: 3차 정규화(3NF) 기반 RDB 스키마 설계, 데이터 사전(Data Dictionary) 수립, 외부 변수 결합 SQL 최적화
- **End-to-End ML & Analytics**: 이종 데이터(시장·재무·기상·로그) 결합 피처 엔지니어링, 통계 검정, 실무 의사결정용 대시보드 구현

---

## Featured Projects

| Project | Domain & Focus | Key Engineering Highlights | Repository |
| :--- | :--- | :--- | :--- |
| **Stock Volatility & Risk-Rating Pipeline Spec** | Financial Data Engineering · Hana Financial TI | • 5개 도메인(기준정보·주가·신용·수급·재무) E2E 파이프라인 역분석 및 명세화<br>• 수정주가, `TERM_TYPE` 재무 선택, **`+1Q` Point-in-Time Join**, QoQ/YoY 예외처리<br>• Next-Quarter **MDD Target** 및 데이터/피처/모델 3단계 재현 검증 체계 수립 | [financial-risk-pipeline-spec](https://github.com/songddochi/financial-risk-pipeline-spec) |
| **119 Emergency Call Forecasting Pipeline** | Spatiotemporal ML · **기상청 공모전 본선 5위** | • 기상·소방·지형·외부 이종 데이터 융합 일별 신고 건수 예측<br>• Count Data 특성을 반영한 **Poisson-Loss CatBoost** (`RMSE 0.8` / `MAE 0.43`)<br>• **SHAP** 변수 기여도 해석 및 실시간 **Streamlit** 관제 대시보드 구축 | [kma-119-forecast-pipeline](https://github.com/songddochi/kma-119-forecast-pipeline) |
| **Restaurant Ops 3NF RDB & Demand System** | Data Modeling · SQL Engineering | • 수기 장부/POS 한계를 해결하는 **3차 정규화(3NF) 8개 테이블** RDB 설계<br>• 날씨·지역 행사·리뷰 데이터를 결합한 SQL 매개변수 쿼리 구현<br>• 발주 오차 **20%+ 개선** 및 식자재 폐기율 **약 15~20% 감소** | [restaurant-rdb-ops-system](https://github.com/songddochi/restaurant-rdb-ops-system) |
| **PUBG Player Behavior Pipeline (G-BTI)** | Large-Scale Log Analytics · ToBig's | • **170,000+ 매치** · 50개 행동 변수 API 수집 파이프라인 구축<br>• **DBSCAN** 비선형 군집화 → **RBF-SVM** 동적 임계값 분류 및 **Mann-Whitney U** 검정<br>• 32개 유저 행동 페르소나(G-BTI) 및 이동 경로 시각화 프로토타입 | [pubg-behavior-analytics-gbti](https://github.com/songddochi/pubg-behavior-analytics-gbti) |

---

## Experience & Leadership

### Work Experience
- **하나금융TI (Hana Financial TI)** — *Big Data & AI Lab Intern* `(2026.07 – Present)`
  - 주식 위험등급평가 ML 데이터 파이프라인 Legacy Code 역분석 및 E2E 데이터 명세화
  - Point-in-Time 시점 정렬 검증, Sentinel/예외값 규칙 식별, 재현성 검증 기준 정립
- **인크루트 (Incruit)** — *Data Team 1 Intern* `(2024.12 – 2025.02)`
  - AI 학습 데이터 구축·가공 파이프라인 운영 및 데이터 검수 체크리스트 표준화로 재작업률 감소

### Activities & Awards
- **기상청 날씨 빅데이터 콘테스트 본선 5위 (입상)** `(2025.08)` — 소방·기상 융합 119 신고 예측 및 대시보드
- **대한산업공학회 · KAIST FIELD CAMP 장려상 (본선 진출)** `(2024.07)` — 미 대선 시나리오별 자동차 공급망/수송비용 최적화 모델(오차율 5% 내)
- **LG Aimers 8th (LG AI 연구원)** `(2026.01 – 2026.02)` — EXAONE 4.0 LLM 경량화(GPTQ/AWQ `W4A16`) `0.5868` 달성 및 기술 세미나 주도
- **투빅스(ToBig's) 22기 회장 / 부회장 & 제1회 MixUP 연합 데이터톤 총괄** `(2024.07 – 2025.08)`
  - WTP 조사 기반 BEP 시뮬레이션으로 참가비 20% 인하, 업스테이지 등 6개 기업 후원 유치, 100명 규모 행사 총괄 ([tobigs-22nd](https://github.com/songddochi/tobigs-22nd))

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-EB4223?style=flat-square)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Education & Certifications
- **경기대학교 (Kyonggi University)** — 산업경영공학과 (Industrial & Management Engineering)
- **Google Analytics 4 (GA4)** Certified · **OPIc** Intermediate Low
