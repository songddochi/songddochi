<div align="center">

# Suhyun Song (송수현)

**Data Engineer · Financial Data Pipelines & Analytics**

*Building reproducible data architectures, Point-in-Time financial pipelines, and decision-ready analytics.*

[![Email](https://img.shields.io/badge/Email-shyun3111%40gmail.com-0064FF?style=flat-square&logo=gmail&logoColor=white)](mailto:shyun3111@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-suhyunsong2111-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suhyunsong2111)
[![GitHub](https://img.shields.io/badge/GitHub-songddochi-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/songddochi)

</div>

---

## Engineering Focus

산업공학(Industrial & Management Engineering) 기반의 정량적 문제 해결력과 금융권 실무 경험을 바탕으로, **데이터 정합성(Data Integrity)과 재현 가능성(Reproducibility)을 최우선으로 하는 데이터 파이프라인**을 설계합니다.

- **Relational Data Modeling & SQL**: 3차 정규화(3NF) 기반 RDB 스키마 설계, 데이터 사전(Data Dictionary) 수립, 외부 변수 결합 SQL 최적화
- **End-to-End ML & Analytics**: 이종 데이터(기상·소방·로그·거시지표) 결합 피처 엔지니어링, 통계 검정, 실무 의사결정용 대시보드 구현
- **Quantitative Optimization**: 시나리오 기반 공급망/수송비용 최적화 모델링 및 데이터 기반 운영 의사결정

---

## Featured Projects

| Project | Domain & Focus | Key Engineering Highlights | Repository |
| :--- | :--- | :--- | :--- |
| **Spatiotemporal Emergency Demand Forecasting** | Spatiotemporal ML · **기상청 공모전 본선 5위** | • 기상·소방·지형·외부 이종 데이터 융합 일별 신고 건수 예측<br>• Count Data 특성을 반영한 **Poisson-Loss CatBoost** (`RMSE 0.8` / `MAE 0.43`)<br>• **SHAP** 변수 기여도 해석 및 실시간 **Streamlit** 관제 대시보드 구축 | [kma-119-forecast-pipeline](https://github.com/songddochi/kma-119-forecast-pipeline) |
| **Commercial F&B 3NF RDB & Demand Analytics** | Data Modeling · SQL Engineering | • 수기 장부/POS 한계를 해결하는 **3차 정규화(3NF) 8개 테이블** RDB 설계<br>• 날씨·지역 행사·리뷰 데이터를 결합한 SQL 매개변수 쿼리 구현<br>• 발주 오차 **20%+ 개선** 및 식자재 폐기율 **약 15~20% 감소** | [restaurant-rdb-ops-system](https://github.com/songddochi/restaurant-rdb-ops-system) |
| **Large-Scale Telemetry & Behavioral Segmentation** | Log Ingestion & ML · ToBig's Conference | • **170,000+ 매치** · 50개 행동 변수 API 수집 파이프라인 구축<br>• **DBSCAN** 비선형 군집화 → **RBF-SVM** 동적 임계값 분류 및 **Mann-Whitney U** 검정<br>• 32개 행동 세그먼트(G-BTI) 분류 및 이동 경로 시각화 프로토타입 | [pubg-behavior-analytics-gbti](https://github.com/songddochi/pubg-behavior-analytics-gbti) |
| **EXAONE 4.0 W4A16 GPTQ Quantization** | LLM Compression · **LG Aimers 8th** | • `LGAI-EXAONE/EXAONE-4.0-1.2B` 대상 `W4A16` GPTQ 양자화 파이프라인 구현<br>• `MANTA-1M` 캘리브레이션 및 파라미터 튜닝으로 **0.5868점(목표 0.51 상회)** 달성<br>• 양자화 원리(GPTQ/AWQ) 도식화 및 팀 내 기술 세미나 주도 | [exaone-w4a16-quantization](https://github.com/songddochi/exaone-w4a16-quantization) |
| **Macro-Scenario Supply Chain Optimization** | Operations Research · **KAIST/KIIE 장려상** | • 미 대선 시나리오(공화당/민주당)별 자동차 원자재 수요·공급망 파급력 분석<br>• 시나리오별 수송비용표 및 목적함수($Z$) 최적화 모델링 (**오차율 5% 내**)<br>• 내연기관차·전기차 최적 수송 배분안 및 순이익 비교 시뮬레이션 | [macro-supply-chain-optimization](https://github.com/songddochi/macro-supply-chain-optimization) |

---

## Experience & Leadership

### Work Experience
- **PwC 컨설팅 (PwC Korea)** — *Financial AX Project Research Assistant (RA)* `(2026.10 – Present)`
  - 금융 고객사 현업 이해관계자 인터뷰를 통한 부서별 업무·데이터 병목 진단 및 전사 AX 워크플로우 도입 실행 방안 도출
  - 국내외 AI 활용 사례 및 규제·법규, Responsible AI 가이드라인 리서치 기반 AI·데이터 거버넌스 활용 기준 수립
- **하나금융융합기술원 (Hana Institute of Technology)** — *Big Data & AI Lab Intern* `(2026.07 – 2026.10)`
  - 금융 ML 데이터 파이프라인의 원천 수집·파생변수·타겟 산출 로직 역분석 및 시계열 데이터 누수 방지(Point-in-Time) 규칙 표준 명세화
  - 국내 주요 금융사 벤치마킹 기반 코어 분석 모델의 현업 계열사 확산(Hub & Spoke) 거버넌스 운영 모델 수립
- **인크루트 (Incruit)** — *Data Team 1 Intern* `(2024.12 – 2025.02)`
  - AI 학습 데이터 구축·가공 파이프라인 운영 및 데이터 품질 진단·검수 체크리스트 표준화로 재작업률 **30% 절감**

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

## Education
- **경기대학교 (Kyonggi University)** — 산업경영공학과 (Industrial & Management Engineering)
