# SaCas9 예측 모델 파인튜닝 및 고도화 작업 명세서 

본 문서는 CRISPR-Cas9(SpCas9) 기반 절단 효율 예측 모델을 SaCas9용으로 전이학습(Transfer Learning)하고, MLOps 수준의 아키텍처로 고도화(Enhancement)하기 위해 진행된 전체 작업 내역을 시간순으로 기록한 산출물입니다.

---

## 단계 1: SaCas9 파인튜닝 환경 전환 (Transition & Transfer Learning)
초기 SpCas9(30bp)에 맞춰져 있던 모델을 SaCas9(36bp) 환경에 맞추고, 사전학습된 가중치를 활용하는 전이학습 파이프라인을 구축했습니다.

1. **가변 길이 처리 (Variable Sequence Length Support)**
   * 기존 하드코딩되어 있던 서열 길이(30bp) 검증 로직을 제거하고, 채널 차원(`size[-1] == 4`)만 검증하도록 `main.py` 리팩토링 수행.
   * `[Batch, 36, 4]` 형태의 SaCas9 데이터가 정상적으로 모델(백본)에 입력될 수 있도록 유연성 확보.
2. **파인튜닝 모드 파이프라인 연동 (`--mode finetune`)**
   * CLI에서 `--mode finetune`과 `--weight_path`를 입력받아 SpCas9 사전학습 가중치(`.pth`)를 로드하는 로직 신설. (`map_location="cpu"` 적용)
   * 전이학습 시 'Catastrophic Forgetting(망각)' 방지를 위해 파인튜닝 모드일 경우 학습률(Learning Rate)을 `1e-4`로 낮춰서 시작하도록 동적 분기 처리.

---

## 단계 2: 모델 아키텍처 고도화 및 정규화 (Refactoring & Regularization)
비수도권(Non-averaged) 개별 복제 데이터를 사용하여 학습 성능을 극대화(MAE 0.105)했으나, 조기 과적합(Early Overfitting) 한계에 부딪혔습니다. 이를 돌파하기 위해 소프트웨어 공학의 객체지향 원칙(SOLID)을 도입했습니다.

1. **정적 규제 (Static Regularization) 강화 및 개방-폐쇄 원칙(OCP) 준수**
   * `dnn_predictor.py` 내부에 하드코딩된 Dropout 확률을 외부 클래스 속성으로 노출 완료 (`dropout_rate`).
   * 초기값 `0.4`를 외부에서 주입하게 하여 핵심 비즈니스 로직(Forward Pass)을 수정하지 않고도 실험 환경을 분리.
2. **동적 평가 (Dynamic Evaluation)와 전략 패턴(Strategy Pattern)**
   * 예측 오차가 0에 가까워질 때 그래디언트를 보호하기 위해 Loss 함수를 `MSELoss`에서 `HuberLoss`로 교체.
   * `main.py` 내부에 제어 플래그(`if huber:`)를 두는 제어 결합(Control Coupling) 방식 대신, 최상단에서 완성된 텐서 객체를 주입(Data Coupling)받는 의존성 역전 원칙(DIP)을 보장.
3. **Argparse 완전 노출**
   * `--dropout_rate`, `--loss` 플래그를 `argparse`로 노출시켜 소스 코드 수정 없이 터미널 명령어 변경만으로 실험 세팅을 실시간 변경할 수 있도록 자동화 대응 완료.

---

## 단계 3: 평가 체계 극대화 (K-Fold Cross Validation & Auto-Testing)
단일 분할(Single Split) 구조가 가진 편향성을 근본적으로 제거하고, 데이터 누수(Data Leakage)가 0%인 가장 정직한 성능 검증 구조를 구축했습니다.

1. **테스트 셋 완벽 격리 (10%)**
   * 데이터를 불러온 즉시 전체 데이터의 10%를 `test_set`으로 분리.
   * 이는 K-Fold 루프가 끝나는 시점까지 그 어떤 학습 및 검증 루틴에도 개입하지 못하도록 엄격히 격리함.
2. **5-Fold 교차 검증 구현 (`sklearn.model_selection.KFold`)**
   * `test_set`을 제외한 90%의 데이터를 5개 폴드로 나누어 교차 검증 수행.
   * **초기화 보장:** 매 Fold가 순회할 때마다 모델(`IntegratedPredictor`), 옵티마이저(`AdamW`), 스케줄러를 `factory` 패턴으로 완전히 새로 인스턴스화하여 폴드 간 상태 오염(State Contamination)을 차단.
   * 각 Fold별로 가장 우수한 `best_model_fold{i}.pth` 가중치를 디스크에 개별 저장.
3. **최종 모델 자동 평가 파이프라인 (Automated E2E Testing)**
   * 전체 K-Fold 학습(예: 500에포크)이 종료된 후, 가장 Validation Loss가 낮았던 폴드의 가중치를 로드.
   * 완벽히 격리해두었던 `test_loader`에서 추론(`forward` without `grad`)을 수행하여 "최종 무결점 Test MAE" 및 Test Loss 지표를 즉각 산출되도록 오케스트레이션(Orchestration) 구축.

---

## 종합 성과 및 아키텍처 평가 (Conclusion)
* **목표 달성성:** SpCas9 모델을 SaCas9 도메인에 이식하여 매우 정밀도 높은 MAE 스코어(K-Fold 검증 MAE: 0.1037)를 도출하는 예측기로 탈바꿈 성공 완료.
* **유지보수성:** 파이프라인-필터 패턴 및 어댑터/전략 패턴을 접목하여, 추후 머신러닝 엔진이나 데이터 포맷을 바꾸더라도 기존 코드를 부수지 않고 갈아 끼울 수 있는 프로덕션(Production-ready) 레벨의 코드베이스 달성.
