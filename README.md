# 리워드 광고 데이터 기반 광고 운영 기준 수립

광고 클릭, 완료, 비용, 마진 데이터를 함께 분석해 운영자가 먼저 점검해야 할 광고를 좁히는 기준을 정리한 프로젝트입니다.

## 문제 정의

리워드 광고는 클릭이 많아도 완료로 이어지지 않으면 운영 가치가 낮을 수 있습니다. 반대로 완료가 많아도 보상 비용과 정산 구조 때문에 마진이 낮거나 손실이 날 수 있습니다. 그래서 단순 클릭 수나 CVR만으로 광고를 판단하지 않고, 반응성, 수익성, 안정성, 규모를 함께 보는 기준을 만들었습니다.

## 분석 흐름

1. 광고 목록, 클릭, 완료, 비용·마진, 시간대 리포트의 분석 단위를 분리했습니다.
2. CVR, 완료당 마진, 클릭당 마진, 매체 의존도, 시간대 의존도 지표를 정의했습니다.
3. 광고 성과를 반응성, 수익성, 안정성, 규모 기준으로 나누어 점검했습니다.
4. 운영자가 먼저 확인해야 할 비효율 광고 유형을 분류했습니다.
5. 결과를 Streamlit 대시보드에서 전체 성과 -> 유형별 점검 -> 개별 광고 상세 흐름으로 볼 수 있게 구성했습니다.

## 주요 결과

- 광고 목록 445,260건, 광고 참여 16,858,465건, 광고 완료 1,475,031건을 분석 목적에 맞게 정리했습니다.
- 클릭 기준, 완료 기준, 광고 기준, 마진 기준이 섞이지 않도록 테이블별 역할을 나누었습니다.
- 기존 광고 유형별 CVR 차이는 확인됐지만, 효과 크기가 작아 기존 유형만으로 운영 판단을 하기에는 한계가 있었습니다.
- 특정 매체 의존, 수익성 낮음, 특정 시간대 의존 등 운영 점검이 필요한 광고 유형을 분리했습니다.
- 광고 품질 점수화와 조기 부진 예측 모델을 통해 운영 점검 대상을 좁히는 방식을 설계했습니다.

## 결과 이미지

### 1. 프로젝트 질문
![프로젝트 질문](images/01_project_goal.png)

### 2. 데이터 구조와 분석 단위
![데이터 구조와 분석 단위](images/02_data_structure.png)

### 3. 통계 분석 결과
![통계 분석 결과](images/03_analysis_result.png)

### 4. 모델링 결과
![모델링 결과](images/04_model_result.png)

### 5. 대시보드 적용 화면
![대시보드 적용 화면](images/05_dashboard_application.png)

## 데이터 출처 및 공개 범위

외부 기업 제공 데이터 기반 프로젝트입니다. 원본 데이터는 보안 및 공개 제한으로 저장소에 포함하지 않았습니다.

- 공개 데이터 링크 없음
- 실행 시 필요한 원본 parquet/csv 파일은 `data/` 폴더에 별도로 배치해야 합니다.

## 노트북 구성

| 파일 | 내용 |
|---|---|
| `notebooks/01_ad_classification_bertopic.ipynb` | 광고 유형 재분류 |
| `notebooks/02_preprocessing_feature_tables.ipynb` | 전처리 및 분석 테이블 구성 |
| `notebooks/03_eda_operation_criteria.ipynb` | EDA 및 운영 기준 분석 |
| `notebooks/04_ml_eda.ipynb` | 모델링 전 EDA |
| `notebooks/05_ml_mart_leakage_control.ipynb` | 모델링 마트 구성 |
| `notebooks/06_model_quality_score.ipynb` | 광고 품질 점수화 모델 |
| `notebooks/07_model_early_underperformance.ipynb` | 조기 부진 예측 모델 |

## 사용 기술

Python, SQL, pandas, NumPy, DuckDB, scipy, scikit-learn, XGBoost, LightGBM, BERTopic, Streamlit, Plotly

## 폴더 구조

```text
reward-ad-performance-analysis/
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ notebooks/
├─ docs/
├─ data/
├─ images/
└─ outputs/model_params/
```

## 실행 참고

노트북은 상대경로 기준으로 정리했습니다. 원본 데이터는 저장소에 포함하지 않았기 때문에 실행하려면 `data/` 폴더에 별도 배치가 필요합니다.
