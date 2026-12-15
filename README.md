# 건물 에너지·용수 수요 예측을 위한 전이학습

한 소비 분야에서 학습한 시계열 모델을 다른 분야의 수요 예측에 활용할 수 있는지 살펴본 학술대회 연구입니다. 생활급탕(DHW), 전력, 용수 소비량을 다룹니다.

## 관련 논문

Sanghyun Ryu, Yunjae Kim, Jiwon Kim, Jihye Shin, Junseok Lee, and Hyeonjoon Moon.
**Model for Prediction of Energy Consumption in Residential Buildings Based on Transfer Learning.**
2023 International Technical Conference on Circuits/Systems, Computers, and Communications (ITC-CSCC).
[IEEE 논문](https://doi.org/10.1109/ITC-CSCC58803.2023.10212830)

이 논문은 주거용 건물의 에너지 소비량을 예측할 때 학습 데이터 부족을 전이학습으로 보완하는 방법을 다룹니다. 저장소에서 관련 실험을 보려면 [생활급탕 사전 학습](notebooks/Source_for_dhw_seq2seq.ipynb)과 [전력 학습 데이터 축소 실험](notebooks/DHW_to_NELEC_sizedown.ipynb)을 참고하세요.

## 연구 질문

생활급탕 소비량으로 사전 학습한 모델을 전력이나 용수 수요 예측에 활용할 수 있을까요? 예측 대상의 학습 데이터가 적은 경우도 함께 살펴봤습니다.

## 실험 방법

1. LSTM 인코더와 디코더로 구성된 시계열 모델을 생활급탕 데이터로 학습합니다.
2. 사전 학습 모델의 일부 층을 고정한 뒤, 예측 대상 데이터로 모델을 추가 학습합니다.
3. 시간 순서대로 학습·테스트 데이터를 나눕니다. 비교 실험에는 SVR, XGBoost, LightGBM, LSTM을 사용했으며, 평가지표는 MAE, MSE, R²입니다.

## 주요 실험 노트북

| 노트북 | 내용 |
| --- | --- |
| [Source_for_dhw_seq2seq.ipynb](notebooks/Source_for_dhw_seq2seq.ipynb) | 생활급탕 시계열 모델 사전 학습 |
| [DHW_to_2_domain.ipynb](notebooks/DHW_to_2_domain.ipynb) | 생활급탕에서 전력 소비 예측으로 전이학습 |
| [DHW_to_NELEC_sizedown.ipynb](notebooks/DHW_to_NELEC_sizedown.ipynb) | 전력 소비 예측에서 대상 학습 데이터가 적은 경우의 전이학습 |
| [DHW_to_new_water.ipynb](notebooks/DHW_to_new_water.ipynb) | 생활급탕에서 용수 소비 예측으로 전이학습 |
| [3_domain_for_ML.ipynb](notebooks/3_domain_for_ML.ipynb) | 각 소비 분야의 머신러닝 모델 비교 |

## 데이터 및 재현

원본 소비량 데이터와 학습된 모델은 비공개입니다. 공개 노트북의 저장된 실행 결과는 제거했으며, 동일한 실험을 재현하려면 원본 CSV와 Keras 모델 파일이 필요합니다.

주요 사용 환경은 Python, TensorFlow/Keras, pandas, NumPy, scikit-learn, XGBoost, LightGBM입니다.
