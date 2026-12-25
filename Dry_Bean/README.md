# IAI Lab 입문 과제 1: Dry Bean 품종 분류

콩 사진에서 측정한 크기와 모양 정보로 7가지 품종을 분류하고, 학습 데이터의 양에 따라 어떤 모델이 유리한지 비교한 프로젝트입니다.

## 데이터

- [UCI Dry Bean Dataset](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset): 13,611개, 변수 16개, 품종 7개
- 중복 68개를 제거한 13,543개를 사용
- Train : Validation : Test = 60 : 20 : 20 (품종 비율 유지, `random_state=42`)

데이터 파일은 저장소에 포함하지 않습니다. 위 링크에서 내려받아 주세요.

## 노트북

| 순서 | 파일 | 내용 |
|---|---|---|
| 1 | [drybean_EDA](Dry_Bean/drybean_EDA.ipynb) | 품종별 분포와 변수 간 관계 확인 |
| 2 | [model_baseline](Dry_Bean/model_baseline.ipynb) | 기본 설정 모델 비교, MLP 학습, 오류 분석 |
| 3 | [DryBean_Feature_Experiment](Dry_Bean/DryBean_Feature_Experiment.ipynb) | 변수 제거, PCA, SIRA와 DERMASON 오류 줄이기 |
| 4 | [drybean_Hyperparameter_Experiment](Dry_Bean/drybean_Hyperparameter_Experiment.ipynb) | 교차검증으로 설정 확정, 최종 테스트 |
| 5 | [DryBean_DataSize_Experiment](Dry_Bean/DryBean_DataSize_Experiment.ipynb) | 학습 데이터 크기별 비교 (5, 10, 30, 100%) |

각 노트북은 따로 실행할 수 있습니다.

## 실행 방법 (Google Colab)

1. 위 UCI 링크에서 데이터를 내려받아 압축을 풉니다.
2. Colab에서 실행할 노트북을 엽니다.
3. `Dry_Bean_Dataset.xlsx`를 `/content`에 업로드합니다.
4. **런타임 > 모두 실행**을 누릅니다.

사용 라이브러리: pandas, numpy, scipy, scikit-learn, PyTorch, matplotlib, seaborn, tqdm, openpyxl

## 결과

### 최종 테스트

Train 데이터의 교차검증(5-fold × 2회)으로 설정을 정한 뒤 테스트했습니다. seed 3개의 평균입니다.

| 모델 | 설정 | Macro-F1 | Accuracy |
|---|---|---|---|
| Dummy | 가장 많은 품종으로 예측 | 0.0593 | 0.2621 |
| Logistic Regression | C=0.1 | 0.9305 | 0.9188 |
| Random Forest | 나무 100개, min_samples_leaf=2 | 0.9289 | 0.9174 |
| **MLP** | 은닉층 (128, 64) | **0.9378** | **0.9270** |

### 학습 데이터 크기별 비교

튜닝하지 않은 기본 설정으로 3회 반복한 Validation Macro-F1의 평균입니다.

| 학습 데이터 | Logistic Regression | Random Forest | MLP |
|---|---|---|---|
| 5% (406개) | **0.9285** | 0.9108 | 0.9231 |
| 10% (812개) | 0.9300 | 0.9171 | 0.9308 |
| 30% (2,437개) | 0.9308 | 0.9242 | **0.9363** |
| 100% (8,125개) | 0.9395 | 0.9347 | **0.9422** |

## 결론

- **데이터가 적을 때(5%)는 Logistic Regression**, **많을 때(30% 이상)는 MLP**의 성능이 더 높았습니다. 10%에서는 두 모델이 비슷했습니다.
- 데이터가 많을 때도 두 모델의 차이는 크지 않아, 속도나 해석이 중요하면 Logistic Regression도 좋은 선택입니다.
- 가장 많이 헷갈린 품종은 SIRA와 DERMASON입니다. 두 품종은 모양을 나타내는 변수의 분포가 많이 겹칩니다.

## 확인하지 못한 점

- 데이터 분할을 하나만 사용했습니다.
- 데이터 크기별로 하이퍼파라미터를 튜닝하지 않았습니다.
- 하이퍼파라미터를 확정하기 전에 기본 설정 모델 두 개를 테스트 데이터로 먼저 평가했습니다. 이 결과는 설정을 고르는 데 사용하지 않았습니다.

## 참고문헌

Koklu, M., & Ozkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. *Computers and Electronics in Agriculture*, 174, 105507.
