# 시뮬레이션 테스트

## 목차
 - [시뮬레이션 테스트](#시뮬레이션-테스트)
 - [데이터 전처리 및 학습 라벨 조합에 따른 모델 성능 테스트](#데이터-전처리-및-학습-라벨-조합에-따른-모델-성능-테스트)
 - [DNABERT 임베딩벡터 학습 능력 테스트](#DNABERT-임베딩벡터-학습-능력-테스트)
 - [SaCas9 파인튜닝 테스트](#sacas9-파인튜닝-테스트)

## 테스트 해석

### 1. 테스트 핵심 목적

* 입력 데이터를 정상적으로 읽어 들일 수 있는지 확인
* 딥러닝 모델의 추론 과정이 시스템 내에서 끝까지 완료되는지 확인
* 최종 결과 파일이 생성되고, 이를 후처리 스크립트가 정상적으로 읽어내는지 확인

### 2. 테스트 설정

* **입력(Input):** 길이 37aa의 단일 단백질 서열 1개
* **샘플 수:** `num-diffn-samples 1` (구조 후보 1개 생성)
* **출력(Output):** 3D 구조 파일 1개 및 점수 파일 1개

### 3. 산출물의 의미

#### CIF 파일 (3D 구조 좌표 데이터)

* **내용:** 단백질의 3차원 원자 좌표를 담고 있는 파일입니다.
* **테스트 결과 검증:** 모델 1개, 체인 1개, 잔기 37개, 원자 320개로 구성된 정상적인 구조가 출력되었음을 확인했습니다.

#### NPZ 파일 (모델 신뢰도 및 랭킹 점수)

* **`aggregate_score`:** 모델이 평가한 최종 종합 점수입니다.
* **`ptm`:** 단일 체인 전체의 구조적 신뢰도를 나타내는 지표입니다.
* **`iptm`:** 체인과 체인 사이 결합 인터페이스의 신뢰도를 나타내는 지표입니다.
* **`clash`:** 예측된 구조에서 체인 간 원자 충돌이 발생했는지 여부를 나타내는 지표입니다.

---

## 테스트 로그
* 2026-04-09: [모델 설치 후 서버 상태](../tree/3D_simulation/docs/dev_reports/server_state_after_modelsetting.md)

* 2026-04-10: [Chai-1 샘플 단백질 시뮬레이션](../tree/3D_simulation/docs/dev_reports/Chai‐1_initial_test.md)

* 2026-04-23: [파싱테스트](../tree/3D_simulation/docs/dev_reports/pasing_Test.md)

* 2026-04-25: [도메인 분할 테스트](../tree/3D_simulation/docs/dev_reports/domain_segmentation.md)

* 2026-04-26: [리사이클 옵션 테스트](../tree/3D_simulation/docs/dev_reports/recycle_test.md)

* 2026-04-27: [Cas12a 시뮬레이션](../tree/3D_simulation/docs/dev_reports/Cas12a_simulation_result.md)

* 2026-04-28: [pam서열 파괴 실험](../tree/3D_simulation/docs/dev_reports/Nagative_test.md)

* 2026-04-30: [단백질-DNA 결합 확인 테스트](../tree/3D_simulation/docs/dev_reports/protein_DNA_binding_Test.md)

---

# 데이터 전처리 및 학습 라벨 조합에 따른 모델 성능 테스트

## 테스트 로그
* 2026-05-06: [데이터 전처리 및 학습 라벨 조합에 따른 모델 성능 테스트](../tree/1D_models/models/SaCas9_model/document/label_combination_test.md)

# DNABERT 임베딩벡터 학습 능력 테스트
* 2026-05-07: [DNABERT로 추출한 임베딩 벡터의 학습 유용성 테스트](../tree/1D_models/models/SaCas9_model/document/DNABERT_Tset.md)

---

# SaCas9 파인튜닝 테스트

* 2026-05-10: [프리트레이닝 결과](../tree/1D_models/models/SaCas9_model/document/pretraining_by_SpCas9.md)
* 2026-05-15: [데이터셋 구성 테스트1](../tree/1D_models/models/SaCas9_model/document/dataset_test1.md)
* 2026-05-15: [데이터셋 구성 테스트2](../tree/1D_models/models/SaCas9_model/document/dataset_test2.md)
* 2026-05-15: [데이터셋 구성 테스트3](../tree/1D_models/models/SaCas9_model/document/dataset_test3.md)
* 2026-05-15: [데이터셋 구성 테스트 최종](../tree/1D_models/models/SaCas9_model/document/dataset_test_final.md)
* 2026-05-18: [과대적합 방지 및 객관적 평가 파이프라인 구축](../tree/1D_models/models/SaCas9_model/document/Anti-Overfitting.md)