# 목차
 - [Rosetta Test](#Rosetta-test)
 - [DNABERT Test](#DNABERT-Test)
 - [Nucleotide Transformer Test](#Nucleotide-Transformer-Test)
 - [Feature Stacking Test](#Feature-Stacking-Test)
 - [모델 심층 분석 테스트](#모델-심층-분석-테스트)
 - [Test Log](#test-log)

# Rosetta test
## Rosetta test1
### 프로젝트 목표 및 가설
* 목표 : SpCas9 단백질과 타겟 DNA 간의 상호작용(특히 PAM 서열 파괴에 따른 영향)을 정량적으로 평가하여, 멀티모달 딥러닝(DNABERT) 모델 학습을 위한 고품질 구조/에너지 피처(Feature)를 추출.

* 가설 증명(PoC) : AI 구조 예측 모델(AlphaFold3, Chai-1)이 억지로 생성한 '거짓 결합(Hallucination)' 구조를, PRODIGY-DNA(거리 기반)가 아닌 PyRosetta(물리력 기반)의 원자 간 척력 점수(fa_rep)를 통해 걸러낼 수 있다.

### 인프라 및 파이프라인 최적화 전략
학교 서버의 강력한 연산력(RTX 4090, i7-13700K)을 활용하되, 제한된 스토리지(25GB) 문제를 극복하기 위한 On-the-fly 데이터 처리 파이프라인 설계.

### 구조 생성
AlphaFold3 / Chai-1을 이용해 .cif 3D 구조 파일 생성.

### 스코어링
PyRosetta로 Total Score, fa_rep(척력), fa_elec(정전기력) 등 주요 에너지 값 추출.

* 즉시 삭제
추출 완료 직후 용량을 차지하는 무거운 .cif 원본 파일을 파이썬 스크립트 상에서 즉시 삭제(os.remove).

* 경량화 보관
스코어 데이터만 CSV 등 가벼운 표 형태로 누적 저장하여 딥러닝 모델의 입력 피처로 활용.

### PyRosetta 스코어링 핵심 지표
전체 구조 점수(Global Score)의 노이즈를 배제하고, PAM 서열 변이에 따른 미세한 물리적 충돌(Steric Clash)을 감지하기 위한 핵심 지표 설정.

* Total Score : 총 구조 에너지 점수. 정상 서열 대비 열역학적 불안정성 상승 확인 (음수 지향).

* fa_rep : 원자 간 반데르발스 척력 (입체 장애). 가장 중요한 지표. 돌연변이 적용 시 비정상적인 수치 폭발(Spike) 확인.

* fa_elec : 정전기력 점수. 수소결합 및 정전기적 인력/척력 변화 확인.

## 트러블슈팅 및 서열 입력값 보정 (Data Debugging)
초기 테스트에서 발생한 논리적 오류들을 수정하고 완벽한 통제 변인을 설정함.

* 가이드 RNA 일치화 : 타겟 DNA(Target Strand) 서열 20bp와 가이드 RNA(Spacer)의 상보성이 완벽히 일치하도록 수정하여 Off-target 노이즈 제거.

* 완전한 단백질 서열 사용 : 잘려나간 반쪽짜리 서열(847 아미노산)로 인해 발생하는 구조적 붕괴를 막기 위해, REC Lobe가 포함된 야생형 SpCas9 전체 서열(1,368 아미노산)로 교체.

* Colab 환경 세팅 우회 : PyRosetta 설치 시 발생한 Conda 경로 충돌 및 인증서(SSL) 에러를 우회하기 위해, 존스 홉킨스 대학 메인 서버에서 .whl 파일을 직접 다운로드(wget --no-check-certificate)하여 다이렉트 설치 완료.

### 최종 PoC(개념 증명) 1:1 비교 시뮬레이션 세팅
오직 PAM 서열(21~23bp 위치)만을 변인으로 통제하여 AlphaFold3/Chai-1의 0번 모델(model_0.cif)을 생성하기 위한 최종 세팅.

* 양성 대조군 (WT - 정상 PAM)
Protein: SpCas9 Full-length (1,368bp)
sgRNA: UCCAGGUCUCGCCUGCUGCA... (스캐폴드 포함 전체 서열)
Target DNA: ACCATCCAGGTCTCGCCTGCTGCA + GGG (정상 PAM) + CCA
Non-Target DNA: TGGCCCTGCAGCAGGCGAGACCTGGATGGT (상보적 서열)

* 음성 대조군 (Mutant - PAM 파괴)
Protein: SpCas9 Full-length (1,368bp)
sgRNA: 양성 대조군과 동일
Target DNA: ACCATCCAGGTCTCGCCTGCTGCA + TTC (파괴된 PAM) + CCA
Non-Target DNA: TGGGAATGCAGCAGGCGAGACCTGGATGGT (변경된 PAM에 맞춘 상보적 서열)

### test1 결과 분석
#### 점수가 비현실적으로 높게 나오고 WT와 MT의 결과가 예상과 완전히 반대로 나옴
* AlphaFold3의 '미세 충돌(Micro-clashes)'
AlphaFold3나 Chai-1은 딥러닝 기반 모델이므로, 원자를 배치할 때 엄격한 물리학 법칙(Lennard-Jones 방정식)을 계산해서 넣는 것이 아니라 '학습된 패턴'에 따라 적당한 위치에 그려 넣습니다.
눈으로 볼 때는 완벽해 보이지만, 실제 원자 단위에서는 원자끼리 0.1~0.2Å(옹스트롬) 정도 미세하게 파고들어 겹쳐있는 상태입니다. Rosetta는 0.1Å만 겹쳐도 "원자가 충돌해 폭발하고 있다!"고 판단하여 fa_rep 점수에 수천, 수만 점의 페널티를 매겨버립니다.

* 점수가 반대로 뒤집힌 이유 (Tighter Packing)
AlphaFold3는 자연계에 존재하는 정상적인 SpCas9(WT) 구조를 학습 데이터에서 수없이 많이 보았습니다. 그래서 WT 서열을 주면 아주 빽빽하고 밀도 있게(Tight) 결합한 상태로 원자들을 구겨 넣습니다.
반면, 한 번도 본 적 없는 돌연변이(PAM 파괴) 구조를 예측할 때는 확신이 떨어져서 원자들을 약간 헐렁하게 배치합니다.
결과적으로 더 빽빽하게 잘 결합된 WT 구조일수록 미세 충돌(Micro-clashes)이 더 많이 발생하여 Rosetta 점수(척력)가 비정상적으로 높게 나오는 역설적인 상황이 발생한 것입니다.

* 전체 점수(Global Score)의 노이즈
Cas9은 1,368개의 아미노산으로 이루어진 초거대 단백질입니다. 지금 확인하신 점수는 단백질 '전체'에서 발생한 충돌 점수를 모두 합친 값입니다. PAM 서열 부위(고작 3bp)에서 발생하는 미세한 척력 차이는, 단백질 반대편에서 발생한 거대한 척력 노이즈에 완전히 파묻혀 버린 상태입니다.

## Rosetta test2
### [Experiment Report] PyRosetta Test 2: AI 구조 예측의 물리적 노이즈 제거 및 계면 에너지 분석

#### 실험 배경 및 테스트 1의 한계 (Background & Limitations)
이전 PyRosetta Test 1에서는 AlphaFold3/Chai-1이 예측한 원시 구조(`.cif`)를 물리화학적 엔진(PyRosetta)에 직접 입력하여 에너지를 스코어링함. 
하지만 정상(WT)과 돌연변이(Mutant)의 점수가 역전되고, `fa_rep`(척력) 점수가 비정상적으로 높게(>10,000) 측정되는 문제가 발생함. 

**실패 원인 분석:**
1. **미세 충돌 (Micro-clashes):** 확산 모델(Diffusion Model) 기반의 딥러닝 예측 구조는 원자 간 0.1~0.2Å 수준의 미세한 겹침이 존재하며, 이는 물리 엔진에서 엄청난 척력 페널티로 계산됨.
2. **글로벌 노이즈 (Global Noise):** SpCas9(1,368aa) 전체에서 발생하는 구조적 노이즈가 PAM 서열(3bp) 변이에 의한 미세한 국소 에너지 변화를 완전히 압도함.

#### 테스트 2의 목표 (Objectives)
단백질-DNA 상호작용을 정량화하고 DNABERT 기반 멀티모달 딥러닝 모델의 고품질 입력 피처(Feature)를 추출하기 위해, 학계 표준 전처리 파이프라인을 도입함.

1. **구조 완화 (Structure Relaxation):** PyRosetta `FastRelax`를 적용하여 딥러닝 예측 구조의 미세 충돌을 물리적으로 해소 (Local Energy Minimization).
2. **계면 점수 추출 (Interface Scoring):** 전체 에너지가 아닌, Cas9 단백질과 타겟 DNA 사이의 결합 자유 에너지($\Delta G$) 및 계면 척력만을 분리하여 계산.

#### 실험 설계 및 방법론 (Methodology)

**통제 변인 (SpCas9 Full-length & sgRNA 고정)**
* Target DNA (WT): `...CTGCTGCA` + **`GGG`** + `CCA` (정상 PAM)
* Target DNA (Mutant): `...CTGCTGCA` + **`TTC`** + `CCA` (파괴된 PAM)

**파이프라인 (Pipeline)**
1. **Pose Initialization:** `.cif` 파일을 PyRosetta `Pose` 객체로 로드.
2. **FastRelax:** `REF2015` 에너지 함수를 기반으로 뼈대 및 측쇄(Side-chain) 원자 재배치. 
3. **InterfaceAnalyzer:** 단백질 가닥(Protein)과 핵산 가닥(DNA/RNA)을 가상으로 분리하여 $\Delta G_{\text{bind}}$ 및 세부 계면 지표 계산.

#### 핵심 평가 지표 (Evaluation Metrics)

| 지표명 | 모듈 | 설명 | 기대 결과 (WT vs Mutant) |
|---|---|---|---|
| **`dG_separated`** | InterfaceAnalyzer | 단백질-DNA 결합 자유 에너지 | WT에서 강한 음수(-) 도출 |
| **`interface_fa_rep`** | InterfaceAnalyzer | 계면 부위 원자 간 반데르발스 척력 | Mutant에서 유의미한 수치 상승 |
| **`dSASA`** | InterfaceAnalyzer | 결합으로 인한 용매 노출 표면적 감소량 | 결합 밀집도 확인 |

### Test2 결과 분석
Test1 결과와 크게 달라지지 않음
#### 실패원인분석
* Test1의 문제점으로 지목되었던 AlphaFold3의 과적합으로 인한 과도한 원자 밀집을 FastRelax로 해결하지 못함
* Jump1이 엉뚱한 곳을 측정한 것으로 추정됨
   * C++ 기반 Rosetta를 python 환경에서 구동하다 발생한 바인딩 에러를 해결하기 위해 문자열로 체인 이름을 지정하는 방식 대신 물리적 연결점(Jump)을 기준으로 나누는 방법을 사용함
   * Jump1 : PyRosetta에서 단백질과 핵산 사이를 가르는 첫번째 연결점
   * 하지만 일반적으로 AlphaFold는 단백질-gRNA-targetDNA 순으로 나열되므로 실제로는 단백질-RNA 사이 결합력을 측정한 것으로  보임 

## Rosetta test3
### 문제 발생: 통제 변인의 붕괴 감지
* **현상:** 첫 핀셋 스코어링(Test 3) 실행 결과, 돌연변이(Mutant)의 DNA 잔기는 60개(30bp 이중나선)로 온전히 감지된 반면, 정상(WT)의 DNA 잔기는 46개로 축소 감지됨.
* **결과적 오류:** WT 구조에서 PAM을 인식하는 핵심 아미노산(Arg1333, Arg1335)에 257.35라는 비정상적인 척력(fa_rep) 페널티가 발생하며, 돌연변이가 정상 서열보다 물리적으로 더 안정적이라는 역전된 수치가 도출됨.

### 1차 원인 분석 및 해결: 입력 서열 길이 불일치
* **원인 규명:** 분석 결과, AlphaFold3(AF3) 시뮬레이션에 입력된 WT DNA 서열은 23bp(20bp 스페이서 + 3bp PAM)였으며, 돌연변이는 30bp(플랭킹 서열 포함)로 설계되어 대조군과 실험군 간의 길이가 불일치했음.
* **구조적 영향:** 23bp DNA의 경우 PAM 서열이 이중나선 맨 끝단에 아슬아슬하게 위치하여, AF3가 끝부분을 안정적으로 쥐지 못하고 뭉개버리는 끝단 풀림(Fraying) 현상이 발생. 이로 인해 257점이라는 극단적인 입체 장애(Clash)가 유발됨.
* **해결 조치:** WT 타겟 DNA 양 끝에 4bp, 3bp의 플랭킹 서열을 추가하여 돌연변이와 동일한 30bp(총 60개 잔기) 구조로 정규화한 뒤 `.cif` 파일을 재생성함.

### 2차 문제 발견: 물리 엔진과 생성 AI의 충돌
30bp로 길이를 맞춘 후 재측정을 진행하여 양쪽 모두 60개의 잔기가 감지되었으나, 여전히 돌연변이의 점수가 WT보다 좋게 나타나는 현상이 관찰됨.

* **원인 1. WT의 과밀착 (Over-packing):** AF3는 학습 데이터에서 자주 본 정상 서열에 대해 "반드시 결합해야 한다"는 편향을 가져, 원자들을 실제 물리 법칙보다 더 비좁게 꽉 맞물리게 생성함. 이로 인해 PyRosetta 측정 시 6.62점의 잔여 척력이 발생.
* **원인 2. Mutant의 환각 (Hallucination):** 결합이 끊어져야 할 돌연변이 서열(`TTC`)에 대해, AF3는 에너지를 억지로 낮추기 위해 DNA 뼈대(Backbone)에 아르기닌을 강제로 끌어다 붙여 -4.40점이라는 비정상적인 가짜 수소결합을 만들어냄.

### 최종 파이프라인 확립: '구조 완화(Relax)' 도입
AF3가 생성한 3D 구조물에 존재하는 억지스러운 오차를 물리적으로 해소하기 위해 파이프라인을 수정함.

* **도입 기술:** 스코어링 직전 PyRosetta의 `FastRelax` 프로토콜을 도입.
* **효과:** 엄격한 물리 엔진이 원자들을 흔들어 재배치함으로써, WT의 억지 척력은 부드럽게 풀려 가장 편안한 상태(안정적인 수소결합)로 안착함. 반면 돌연변이의 가짜 수소결합은 물리 법칙을 이기지 못하고 끊어져 결합력을 상실하는 '실제 물리적 진실'을 구현할 수 있게 됨.

### 고찰: 머신러닝(DNABERT) 피처로서의 타당성 검증
이러한 과정을 거쳐 추출된 핀셋 스코어는 1차원 서열 언어 모델(DNABERT)의 맹점을 보완하는 완벽한 3차원 물리 피처로 기능할 수 있음이 확인됨.

| 분류 | 역할 및 한계 극복 | 예상 효과 |
|---|---|---|
| **1D 서열 피처** | 서열 전체의 열역학적 안정성, GC 함량, 통계적 문맥 파악 (물리적 실체 인지 불가) | 범용적 패턴 학습 및 기초 임베딩 형성 |
| **3D 물리 피처** | 엄밀한 물리 법칙에 기반한 PAM 부위의 수소결합 유무 및 공간적 입체 장애(척력) 수치화 | **잘못된 양성(False Positive)의 강력한 기각(Veto).** 미등록 돌연변이에 대한 일반화 성능 극대화 |

* **향후 확장 방향:** 현재 확립된 PAM 핀셋 스코어링에 더해, 타겟 인식의 또 다른 핵심인 **시드 영역(Seed Region, RNA-DNA 1~10bp)**의 상호작용 에너지를 추가 핀셋으로 추출하여 병합한다면, 예측 모델의 성능을 산업계 수준으로 더욱 끌어올릴 수 있을 것으로 판단됨.

---

# DNABERT Test
## draft
### DNABERT-2 파인튜닝 A/B 테스트 계획 (6단계)

* 1단계: 데이터 세트 준비 및 단일 분할 고정 (Data Setup)
** 데이터 3분할: 전체 SpCas9 데이터를 Train (80%) / Validation (10%) / Test (10%) 비율로 분할.
** 난수 고정 (Seed 42): random_state=42로 고정하여 모든 모델이 100% 동일한 서열 데이터를 평가받도록 세팅.
** 파일 독립 저장: train.csv, val.csv, test.csv로 분리 저장하여 향후 모든 실험에서 공통 참조.

* 2단계: [신규] 순정(Vanilla) 베이스라인 모델 작성 및 평가
K-Fold와 스케줄러 등을 제외하고, 가장 가벼운 기본 딥러닝 베이스라인을 새로 작성하여 기준점(Floor)을 잡습니다.
** 아키텍처 구성:
  - Input: One-hot Encoding (4개 채널)
  - Backbone: 1D CNN + Bi-LSTM + Linear Layer (기본 회귀 헤드)
** 통제된 학습 조건:
  - K-Fold 적용 없이 train.csv로만 학습
  - val.csv 손실(Loss)을 감지하여 Early Stopping만 적용 (최적 가중치 저장)
  - Loss는 가장 기본인 MSE Loss, Optimizer는 AdamW로 고정
** 최종 평가: 고정된 test.csv로 딱 한 번 추론하여 스피어만 상관계수(rho) 산출.

* 3단계: 코랩(Colab) 파인튜닝 환경 세팅 (Setup)
** Colab T4 GPU 환경: pip install transformers datasets accelerate evaluate 라이브러리 구성.
** 사전 학습 모델 로드: Hugging Face의 zhihan1996/DNABERT-2-117M 및 BPE 토크나이저 불러오기.
** 회귀 헤드 설정: AutoModelForSequenceClassification 기반으로 출력 노드를 1개로 설정(num_labels=1).

* 4단계: DNABERT-2 파인튜닝 가동 (Fine-Tuning)
2단계의 순정 베이스라인과 동일한 단일 Split 데이터 및 평가 로직으로 파인튜닝을 진행합니다.
** 하이퍼파라미터 조건:
  - Learning Rate: 2e-5 (사전 학습된 언어지식 보호)
  - Batch Size: 32 또는 64
  - Loss & Optimizer: MSE Loss, AdamW (weight_decay=0.01)
  - Early Stopping: val.csv 기준 patience=3 적용
** 가중치 저장: 검증 성능이 가장 높은 모델 체크포인트를 구글 드라이브에 저장.

* 5단계: 1:1 정량 성능 비교 (Evaluation)
동일한 test.csv 세트에 대해 순정 베이스라인과 DNABERT-2를 1:1로 직접 비교합니다.
** 비교 지표: Spearman (rho), Pearson (r), MSE / MAE
** 순정 Baseline 수치와 DNABERT-2 수치의 개선 폭을 정량적으로 산출.

* 6단계: 오답 및 위치 문맥 분석 (Error Analysis)
** 특이 서열 추출: 순정 베이스라인은 크게 틀렸으나 DNABERT-2는 정확히 예측한 Test 샘플들을 별도로 뽑아냅니다.
** 위치 민감도 검증: 시드 영역(1~10bp)의 변이 패턴이나 특정 GC 함량 구간에서 DNABERT-2가 "서열 내 위치 문맥을 얼마나 잘 다루는지" 오답 노트를 작성하여 비교 결과를 논리적으로 뒷받침합니다.

## 세부계획서

### 1단계: 데이터 세트 준비 및 단일 분할 고정 세부 실행 계획서

#### 1. 개요 및 목표
* **목표:** 두 비교 모델(순정 CNN+RNN vs DNABERT-2)이 완벽하게 동일한 조건에서 학습 및 평가받을 수 있도록, 원본 SaCas9 데이터를 Train/Val/Test 3개의 독립된 파일로 영구 분할하여 저장합니다.
* **핵심 원칙:** '난수(Seed) 고정'과 '평가 데이터(Test)의 완전한 격리'를 통해 실험의 재현성과 신뢰도를 100% 보장합니다.

#### 2. 세부 단계별 구현 계획

##### Phase 1.1: 원본 데이터 로드 및 유효성 검사 (Data Loading)
* **파일 로드:** 로컬 또는 구글 드라이브에 위치한 원본 SaCas9 통합 데이터 세트(`.csv` 또는 `.xlsx`)를 Pandas DataFrame으로 읽어 들입니다.
* **타겟 컬럼 추출:**
  - 서열(Sequence) 데이터를 담고 있는 문자열 컬럼 식별
  - 정답(Label)이 되는 절단 효율(Cleavage Efficiency) 또는 스코어 실수형(Float) 컬럼 식별
* **결측치 처리:** 서열이나 라벨 데이터에 결측값(NaN)이 존재하는 행(Row)은 학습 오류를 방지하기 위해 사전에 제거(Drop)합니다.

##### Phase 1.2: 난수 고정 및 셔플링 (Seed Fixing & Shuffling)
* **Seed 고정:** 파이썬 내장 라이브러리, Numpy, Scikit-learn의 무작위 난수를 42로 엄격하게 고정합니다. (예: `np.random.seed(42)`)
* **전체 셔플링:** 원본 데이터프레임의 행(Row) 순서를 `random_state=42`를 적용하여 전체적으로 한 번 섞어줍니다(Shuffle). 이를 통해 특정 실험군 데이터가 한쪽으로 몰리는 현상을 방지합니다.

##### Phase 1.3: 8:1:1 비율 3분할 (Data Splitting)
Scikit-learn의 `train_test_split` 모듈을 두 번 연속 사용하여 데이터를 정확한 비율로 나눕니다.
* **1차 분할:** 전체 데이터의 80%를 Train Set으로, 나머지 20%를 Temp Set으로 분리합니다. (`random_state=42`)
* **2차 분할:** Temp Set을 다시 5:5(전체 기준 10%:10%) 비율로 나누어 Validation Set과 Test Set으로 최종 분리합니다. (`random_state=42`)

##### Phase 1.4: 독립 파일 저장 (File Saving)
* **CSV 저장:** 분할된 3개의 DataFrame을 각각 `train.csv`, `val.csv`, `test.csv`라는 이름으로 디스크(또는 구글 드라이브 공유 폴더)에 저장합니다.
* **인덱스 제거:** 데이터 저장 시 파일 용량 최적화 및 로드 시 에러 방지를 위해 기존 Pandas 인덱스는 제외(`index=False`)하고 저장합니다.

##### Phase 1.5: 분할 무결성 검증 (Integrity Check)
스크립트의 마지막 단에서 분할이 정상적으로 이루어졌는지 화면에 출력하여 확인합니다.
* **데이터 개수 확인:** Train, Val, Test 세트의 행(Row) 개수가 8:1:1 비율에 맞게 정확히 분배되었는지 콘솔에 출력합니다.
* **중복 방지 확인:** Test 데이터의 서열이 Train 데이터에 실수로 포함(Data Leakage)되지 않았는지 교집합 검사를 수행하여 무결성을 최종 검증합니다.

### 2단계: 순정(Vanilla) 베이스라인 모델 구축 세부 실행 계획서

#### 1. 개요 및 목표
* 목표: DNABERT-2와의 순수한 서열 인지 능력 비교를 위해, 복잡한 하이퍼파라미터 튜닝이나 앙상블 기법(K-Fold 등)이 배제된 가장 기본적인 형태의 One-hot CNN+RNN 회귀 모델을 구축합니다.
* 개발 환경: PyTorch 기반 (로컬 서버 또는 Colab 환경 모두 호환되도록 구성)

#### 2. 세부 단계별 구현 계획

##### Phase 1: 데이터 로드 및 전처리 (Data Preprocessing)
* 데이터셋 분리 로드: 1단계에서 분할하여 고정해 둔 `train.csv`, `val.csv`, `test.csv` 파일을 각각 개별적으로 읽어 들입니다.
* 원-핫 인코딩(One-hot Encoding) 파이프라인: 
  - A, C, G, T 4개의 염기를 `[1,0,0,0]` 형태의 4채널 텐서로 변환하는 경량 인코더 함수 구현.
  - 모델에 입력될 최종 피처 형태(Shape): `(Batch_Size, 4, Sequence_Length)`
* PyTorch DataLoader 구성: 
  - Train Loader: `batch_size=64`, `shuffle=True`
  - Val/Test Loader: `batch_size=64`, `shuffle=False` (순서 고정)

##### Phase 2: 순정 아키텍처 설계 (Model Architecture)
복잡한 커스텀 어댑터(Adapter) 구조를 통합하고, 특징 추출과 시퀀스 학습의 기본기에만 충실한 직관적인 단일 클래스(`nn.Module`) 모델로 작성합니다.
* Feature Extractor (1D CNN): 
  - `nn.Conv1d` 레이어를 사용하여 서열 내 국소적인 특징(k-mer 모티프) 추출 (커널 사이즈 3~5 내외).
  - 활성화 함수: `ReLU` (Dropout 최소화 또는 제거)
* Sequence Learner (Bi-LSTM): 
  - CNN의 출력 피처맵을 넘겨받아 서열의 양방향(Bidirectional) 문맥 의존성 파악.
* Regressor (Linear Head):
  - Fully Connected Layer(`nn.Linear`)를 거쳐 최종적으로 1차원 스칼라 값(예측 절단 효율 점수)을 출력.

##### Phase 3: 학습 루프 및 통제된 환경 세팅 (Training Pipeline)
K-Fold 교차 검증과 학습률 스케줄러(ReduceLROnPlateau)를 완전히 제거한 순방향 학습 루프를 구성합니다.
* 손실 함수(Loss): 기본 `nn.MSELoss()` 적용 (기존 Huber Loss 등 특정 오차에 강건한 함수 배제).
* 최적화 함수(Optimizer): `torch.optim.AdamW` (학습률 고정, 예: `lr=1e-3`).
* 커스텀 조기 종료(Early Stopping) 구현: 
  - 매 에포크마다 `val.csv`를 통한 Validation Loss 측정.
  - 지정된 횟수(예: `patience=7`) 동안 검증 손실 개선이 없으면 학습을 조기 종료.
  - 가장 성능이 좋았던 에포크의 모델 가중치만 `best_vanilla_baseline.pth` 파일로 디스크에 저장.

##### Phase 4: 단일 평가 및 지표 산출 (Evaluation)
학습 루프가 완전히 종료된 후, 격리된 Test Set에 대해 단 한 번의 검증을 수행합니다.
* 가중치 복원: 디스크에 저장된 최적 가중치(`best_vanilla_baseline.pth`)를 모델에 다시 로드.
* Test 루프 실행: `test.csv` 데이터를 모델에 통과시켜 모든 배치에 대한 예측값(Predictions) 리스트와 실제 정답(Labels) 리스트를 수집하여 1차원 배열로 병합.
* 정량 지표 계산 (`scipy.stats` 및 `sklearn.metrics` 패키지 활용):
  1. 스피어만 상관계수 (Spearman's rho): 서열 간 상대적 순위 예측력 측정 (비교 핵심 지표)
  2. 피어슨 상관계수 (Pearson's r): 선형 상관관계 측정
  3. 절대 오차 (MAE) 및 평균 제곱 오차 (MSE)
* 결과 로깅: 최종 산출된 4가지 평가 지표 수치를 콘솔 화면에 명확하게 출력하여 DNABERT-2와의 비교 기준점으로 기록.

## DNABERT 테스트 중단 및 모델 변경

### 1. DNABERT-2 도입 시 발생한 핵심 문제점

DNABERT-2(`zhihan1996/DNABERT-2-117M`) 및 관련 미러 모델을 사용하는 과정에서, 연구실 커스텀 코드(`trust_remote_code=True`)와 현대적 PyTorch/Hugging Face 인프라 간의 충돌로 인해 다음과 같은 세 가지 구조적 병목이 발생했습니다.

> **[DNABERT-2 도입 시 에러 연쇄 발생 구조]**
> 1. 커스텀 코드(trust_remote_code=True) 필수 요구
>      ├─> 최신 Transformers 버전 충돌 -> TokenizerBackend 인식 불가 (Version Lock 필요)
>      ├─> 커스텀 Attention 구현(triton) 강제 -> GPU 컴파일 에러 (trans_b=True 미지원)
>      └─> 비공개/비관리 미러링 저장소 의존 -> HTTP 401 Unauthorized / KeyError: 'dnabert2'

#### 커스텀 코드와 라이브러리 버전 종속성 충돌
* **원인:** DNABERT-2는 공식 라이브러리 표준 모듈이 아닌, 원작자들이 작성한 별도의 파이썬 스크립트(`bert_layers.py`, 토크나이저 등)를 동적으로 호출하는 방식을 사용합니다.
* **증상:** 최신 `transformers(≥4.40)` 환경에서는 커스텀 토크나이저의 `TokenizersBackend` 클래스를 인식하지 못하는 오류가 발생하며, 이를 피하기 위해 구버전(`4.38.0`)으로 다운그레이드할 경우 Hugging Face 내부의 자동 클래스 매핑(AutoConfig) 규격과 충돌(`KeyError: 'dnabert2'`, `ValueError: config_class mismatch`)하는 연쇄 이슈가 발생했습니다.

#### Triton 및 FlashAttention 컴파일 호환성 버그 (치명적 원인)
* **원인:** 모델 커스텀 코드(`flash_attn_triton.py`) 내부에 최신 GPU 컴파일러(`triton`)에서 지원이 중단된 옛날 문법(`tl.dot(q, k, trans_b=True)`)이 하드코딩되어 있습니다.
* **증상:** 모델이 가중치를 메모리에 로드하더라도, 첫 번째 입력 배치를 넣어 순전파(Forward Pass) 연산을 수행하는 순간 컴파일 예외(`TypeError: dot() got an unexpected keyword argument 'trans_b'`)를 발생시키며 크래시가 발생했습니다.
* **한계:** `config.use_triton = False` 옵션이나 몽키 패치(Monkey Patching) 등 외부 제어를 시도하더라도, 코드 내부에 기본 선언된 `import triton` 및 예외 처리 없는 강제 호출 블록으로 인해 코드 원본을 직접 조작하지 않고는 정상 작동이 불가능했습니다.

#### 오픈소스 생태계 미러 모델의 신뢰성 및 관리 부족
* **원인:** 원본 모델의 에러를 회피하기 위해 제작된 제3자의 미러링 모델(`cmarkea`, `multimolecule` 등)은 비공개(Private/Gated) 처리되어 다운로드가 차단(`401 Unauthorized`)되거나, 해당 미러 배포자의 자체 라이브러리를 추가로 요구하여 유지보수성(Maintenance Risk)과 연구 재현성 측면에서 부적합했습니다.

---

### 2. Nucleotide Transformer로의 모델 변경 이유 및 이점

상기 엔지니어링 한계를 극복하고, 유전체 도메인 모델로서의 분석 성능을 높이기 위해 **Google DeepMind 파트너사 InstaDeep**이 개발한 **Nucleotide Transformer(500M Human Ref)**로 전격 전환을 결정했습니다.

#### 100% Hugging Face 표준 아키텍처 호환성 (Native Support)
* **엔지니어링 안정성:** `trust_remote_code=True` 인자나 불안정한 외부 파이썬 스크립트에 전혀 의존하지 않습니다. 
* Hugging Face 정식 내장 모듈(`EsmForSequenceClassification`, `AutoModelForSequenceClassification`)로 로드되므로, PyTorch, Accelerate 및 Triton 버전에 관계없이 **단 1건의 충돌 에러 없이 안정적으로 텐서 순전파(`Loss: 0.7870`)를 완료**했습니다.

#### 압도적인 파라미터 체급 및 고도화된 표현력 (Representation Capacity)
* **체급 비교:**
  * **DNABERT-2:** 1.17억 개 (117M) 파라미터
  * **Nucleotide Transformer:** **4.8억 개 (500M) 파라미터** (약 4배 대형화)
* **도메인 적합성:** 인간 유전체(Human Reference Genome) 및 멀티 스피시즈 서열을 사전 학습하여, CRISPR 표적 서열(64bp 내외)의 미세한 문맥 차이와 절단 효율 간의 관계를 포착하는 데 더 우수한 특성(Feature) 추출 능력을 제공합니다.

#### 연구 신뢰도 및 장기적 파이프라인 유지보수성
* 개인 혹은 단일 연구실 수준의 불안정한 커스텀 모델과 달리, 글로벌 산업/학계 베이스라인으로 검증된 공식 모델이므로 향후 배포, 논문 출판, 그리고 지속적인 실험 재현성 보장 측면에서 확고한 이점을 갖습니다.

---

### 3. 모델 변경 전후 비교 요약

| 비교 항목 | DNABERT-2 (칭화대/미러 모델) | Nucleotide Transformer (InstaDeepAI) |
| :--- | :--- | :--- |
| **파라미터 수** | 117,069,313 (117M) | **480,439,522 (약 500M)** |
| **아키텍처 호환성** | 연구용 커스텀 코드 (`trust_remote_code=True` 필수) | **Hugging Face Native (`EsmForSequenceClassification`)** |
| **주요 에러 발생** | • TokenizerBackend 버전 불일치<br>• Triton 컴파일 에러 (`trans_b=True`)<br>• `KeyError: 'dnabert2'` 아키텍처 충돌 | **없음 (0%)** |
| **GPU 컴파일 속성** | 강제 하드코딩된 옛날 Triton 문법 사용 | **표준 PyTorch / Eager Attention 완벽 호환** |
| **순전파 검증 결과** | 연산 실패 및 크래시 반복 | **즉시 통과 (`Loss = 0.7870` 정상 출력)** |
| **실무 안정성/재현성** | 미러 배포자 및 버전 변경에 따른 중단 위험 | **최고 수준 (장기적 파이프라인 운영 최적화)** |

---

### 4. 결론 및 향후 진행 계획

DNABERT 계열 모델이 겪는 소프트웨어 엔지니어링 및 의존성 이슈는 **연구용으로 공개된 커스텀 코드의 호환성 결여**에서 비롯된 기술적 한계였습니다. 

이를 **Nucleotide Transformer(500M)**로 변경함으로써 엔지니어링 복잡도를 0으로 낮추고, 파라미터 체급을 4배 키워 딥러닝 회귀 분석 성능의 잠재력까지 확보했습니다. 

1단계(전처리)부터 3단계(안전한 모델 로드 및 Forward Test 검증)까지 검증되었으므로, **향후 단계(Phase 4)에서는 Hugging Face `Trainer` API를 적용하여 CRISPR 절단 효율을 고정밀로 예측하는 미세조정(Fine-Tuning) 학습을 진행할 계획**입니다.

---

# Nucleotide Transformer Test

* 기존 DNABERT 모델의 기술적 문제를 탈피하기 위해 Nucleotide Transformer 모델로 변경
* 기존 DNABERT 모델 테스트 계획의 1,2 단계 결과물은 그대로 활용
* 파인튜닝 환경 세팅 및 가동 모델을 Nucleotide Transformer로 변경하여 수행

## 결과

[순정 베이스라인 최종 성능 지표 (Floor)]

----------------------------------------

Spearman correlation (ρ) : 0.7661 (비교 핵심 지표)

Pearson correlation (r) : 0.7712

Mean Absolute Error (MAE): 0.1207

Mean Squared Error (MSE) : 0.0231

----------------------------------------



[Phase 4 파운데이션 모델 최종 성능 지표]

----------------------------------------

Spearman correlation (ρ) : 0.7867 (비교 핵심 지표)

Pearson correlation (r) : 0.7990

Mean Absolute Error (MAE): 0.1087

Mean Squared Error (MSE) : 0.0208

----------------------------------------

* 결과분석

1. Spearman correlation : 0.76 -> 0.79

** 수치만 놓고 보면 0.76에서 0.78로 약 0.02(2%) 정도 상승
** DNA 서열 데이터만 넣어서 예측하는 모델은 보통 스피어만 상관계수 0.80 부근을 서열만으로 도달할 수 있는 이론적 한계치이므로 천장에 근접한 것으로 보임
** 이미 기존 베이스 모델이 0.76이라는 높은 수치를 기록했기 때문에 증가율이 크지 않았음

2. 오차율(MAE, MSE)의 10% 감소

* **MAE (0.1207 ➔ 0.1087):** 절대 오차가 약 **10% 감소**했습니다.
* **MSE (0.0231 ➔ 0.0208):** 분산 오차 역시 약 **10% 감소**했습니다.

3. 기준 모델(SpCas9_SaCas9)과 비교
* mse의 경우 기준 모델은 Huber Loss을 사용하였고 해당 모델의 경우 mse를 사용하여 단순 비교가 어려움
* test_mae : 0.1197 -> 0.1087로 개선
* 파운데이션 모델에 파인튜닝만 한 상태이므로 k-fold validation 등 기준 모델에 적용된 최적화를 적용하면 추가 성능 개선이 이루어질것으로 기대됨.

---

# Feature Stacking Test

## 1단계: Nucleotide Transformer(NT) 은닉 상태(Hidden States) 추출

* **목표:** 파인튜닝된 NT 모델을 예측기가 아닌 특성 추출기(Feature Extractor)로 활용합니다.
* **세부 구현:**
* 기존에 학습된(Spearman ρ 0.7867 달성) NT 모델 가중치를 불러옵니다.
* 모델 추론 시 분류 헤드(Classification Head)를 통과한 스칼라 값이 아닌, 모델의 마지막 층 출력값인 `last_hidden_state`를 반환하도록 파라미터(`output_hidden_states=True` 등)를 설정하여 임베딩 텐서를 추출합니다.


## 2단계: 위치 정보 보존을 위한 텐서 평탄화 (Flattening)

* **목표:** 트리 모델 입력을 위해 차원을 축소하되, 절단 효율에 결정적인 위치 정보(공간 해상도) 소실을 방지합니다.
* **세부 구현:**
* 1단계에서 추출된 `[batch_size, sequence_length, hidden_size]` 형태의 3차원 텐서에 절대 Mean Pooling을 적용하지 마세요.
* 대신 `.view()`나 `.reshape()`(PyTorch 기준) 등을 사용하여 `[batch_size, sequence_length * hidden_size]` 형태의 거대한 1차원 배열로 평탄화(Flattening) 처리를 수행합니다.


## 3단계: 물리·열역학적 스칼라 피처 연산 및 병합 (Concatenation)

* **목표:** 서열 임베딩만으로 부족한 2차 구조 및 열역학적 정보를 명시적 수치로 보완합니다.
* **세부 구현:** 주어진 서열 데이터를 바탕으로 다음 4가지 라이브러리를 각각 호출하여 스칼라 피처를 추출합니다.
1. **최소 자유 에너지 (MFE):** `ViennaRNA` 패키지를 활용하여 RNA 이차 구조 형성 시의 에너지를 계산합니다.
2. **DNA-RNA 하이브리드 결합 에너지 (ΔG):** `primer3-py` 패키지를 활용하여 산출합니다.
3. **녹는점 (Tm):** `Biopython`의 `Bio.SeqUtils.MeltingTemp` 모듈을 활용하여 계산합니다.
4. **GC 함량 (GC Content):** `Biopython`의 `Bio.SeqUtils.gc_fraction` (또는 `GC`) 모듈을 활용하여 계산합니다.

### 3단계 개선안 및 적용 내역

1. DNA-RNA 하이브리드 결합 에너지(ΔG) 계산 방식 수정

문제점: 초기 코드에서는 primer3.calc_hairpin()을 사용하여 단일 서열의 자가 구조 안정성(Intramolecular)만을 평가했습니다. 이는 가이드 RNA와 타겟 DNA 간의 실질적인 결합 안정성을 묘사하는 원래 프로젝트 계획(RNAduplex 활용)과 다소 차이가 있었습니다.

적용 내역:

Biopython의 Seq.reverse_complement().transcribe() 기능을 활용하여 타겟 DNA로부터 생물학적으로 올바른 방향성을 가진 상보적 가이드 RNA 서열을 생성했습니다.

파라미터 호환성을 위해 타겟 DNA의 'T'를 'U'로 임시 치환한 뒤, ViennaRNA 패키지의 RNA.duplexfold() 모듈을 사용하여 두 가닥 사이의 이종 결합 에너지(Intermolecular)를 정확하게 산출하는 로직으로 전면 교체했습니다.

2. MFE 계산 시 명시적 RNA 서열 변환

문제점: ViennaRNA 패키지의 RNA.fold() 함수는 기본적으로 RNA 열역학 파라미터를 사용하도록 설계되었으나, 기존 코드에서는 DNA 타겟 서열을 그대로 입력하고 있었습니다.

적용 내역: 데이터 무결성을 확보하기 위해 seq.replace("T", "U") 코드를 추가하여, 입력되는 모든 DNA 서열을 RNA 형태(Uracil)로 명시적으로 치환한 후 최소 자유 에너지를 계산하도록 수정했습니다.

3. 모델 학습 에러 방지를 위한 결측치(NaN) 예외 처리

문제점: 입력 서열의 길이가 극도로 짧거나 구조를 형성할 수 없는 특정 염기 조합의 경우, 열역학 연산 라이브러리들이 nan(Not a Number)을 반환할 가능성이 있었습니다. 이러한 결측치는 XGBoost 모델 훈련 시 치명적인 에러나 성능 저하를 유발합니다.

적용 내역: math.isnan() 함수를 도입하여 MFE, 하이브리드 결합 에너지, 녹는점(Tm), GC 함량 등 연산된 모든 피처 값을 사전 검사하는 방어 코드를 구축했습니다. 연산 불가(nan) 판정 시 해당 물리적 상호작용이 존재하지 않는 것으로 간주하여 중립적인 수치인 0.0으로 대체하도록 안전장치를 적용했습니다.

* 연산이 완료된 4개의 연속형 변수 열(Column)을 2단계에서 평탄화한 NT 임베딩 벡터의 뒤에 병합(Concatenation)하여 최종 훈련 피처 세트(X)를 구축합니다.



## 4단계: 트리 기반 모델 학습 및 베이스라인 성능 비교 지표 출력

* **목표:** 통합된 정형 데이터를 바탕으로 예측 모델을 학습하고, 기존 파인튜닝 모델과의 성과를 동일선상에서 비교합니다.
* **세부 구현:**
* 3단계에서 구성된 피처 세트(X)와 절단 효율 라벨(Y)을 XGBoost 또는 LightGBM 모델에 입력하여 재학습시킵니다.
* 고정된 Test 데이터셋에 대해 추론을 수행하고, `evaluate` 또는 `scipy.stats` / `sklearn.metrics`를 사용하여 다음 4가지 지표를 산출합니다.

```text
[Phase 4-2 이종 모델 융합 최종 성능 지표]
----------------------------------------
Spearman correlation (ρ) : [계산된 값] (비교 핵심 지표)
Pearson correlation (r)  : [계산된 값]
Mean Absolute Error (MAE): [계산된 값]
Mean Squared Error (MSE) : [계산된 값]
----------------------------------------

```

## 결과분석

이전 파인튜닝 결과와 비교

Spearman ρ: 0.7867 ➔ 0.7981 (목표치 0.80에 사실상 도달)

MSE: 0.0208 ➔ 0.0196 (오차율 감소)

---

# 모델 심층 분석 테스트

## 모델 심층 분석 및 XAI 비교 검증 계획서

### 1. 테스트 개요 및 목적
* **대상 모델**:
  * **Model A (이전 모델)**: One-hot CNN + RNN 기반 SaCas9 전이학습 모델 (`finetuning_refactoring`)[cite: 2]
  * **Model B (현재 모델)**: Nucleotide Transformer(NT) Flattened 임베딩 + 물리·열역학 피처 결합 XGBoost 융합 모델 (`NT Test` Phase 4-2)[cite: 1]
* **핵심 목적**:
  * 단순 정량 지표 상승(Spearman $\rho$: 0.7661 $\rightarrow$ 0.7981, MSE: 0.0231 $\rightarrow$ 0.0196)을 넘어 모델 내부의 생물학적 메커니즘 학습 여부 검증[cite: 1].
  * 1:1 대조가 가능한 공통 벤치마크와 현재 모델 전용 심층 분석으로 이원화하여 연구 타당성 및 설명 가능성 확보[cite: 1, 2].
  * 도출된 해석 데이터를 통해 모델 튜닝(A) 피드백 제공 및 시연용 XAI 대시보드(C) 데이터베이스 구축.

### 2. 분석 대상 및 평가 데이터셋
* **고정 테스트셋**: 5-Fold 교차 검증에서 완전히 격리된 10%의 SaCas9 독립 Testset 활용[cite: 2].
* **케이스 스터디 표본 서열 (Case Study Subsets)**:
  * **일치군 (Concordant)**: 두 모델 모두 실제 절단 효율과 유사하게 높은/낮은 수치를 예측한 서열.
  * **역전군 (Discordant - 핵심 분석군)**: Model A에서는 큰 오차를 보였으나 Model B에서 잔차가 대폭 감소한 서열 (물리 피처 도입에 따른 오차 개선 메커니즘 추적)[cite: 1, 2].

### 3. 세부 분석 및 검증 체계

#### [트랙 1] 공통 벤치마크: 이전 모델 vs 현재 모델 1:1 메커니즘 대조

* **1. 인실리코 포화 돌연변이 분석 (In-silico Saturation Mutagenesis, ISM)**
  * **원리**: 36bp 타겟 서열의 각 위치를 3가지 다른 염기로 가상 치환한 돌연변이체 전수 생성 ($36 \times 3 = 108$개 변이체 per sequence)[cite: 2].
  * **수행 방식**: Model A와 Model B의 `predict()`를 통해 변이 서열의 예측 효율 변화량($\Delta \text{Score} = \text{Score}_{\text{mutant}} - \text{Score}_{\text{wildtype}}$) 산출. Model B는 서열 치환에 따른 물리 피처($\Delta G$, MFE 등)를 실시간 재계산하여 입력[cite: 1].
  * **산출물**: $4 \times 36$ 크기의 염기 치환 민감도 히트맵 (Sensitivity Matrix).
  * **검증 가설**: SaCas9 핵심 PAM(`NNGRRT`) 및 Seed 영역(PAM 인접 1~8bp) 변이 시 Model B가 Model A 대비 훨씬 더 민감하게 효율 급락을 반영하는지 대조.

* **2. 가상 미스매치 허용도 프로파일링 (Mismatch Tolerance Mapping)**
  * **원리**: PAM 인접 시드 영역부터 원위부(Distal) 영역까지 단계적으로 1~3bp 미스매치를 유발하여 예측값 감소 추세 추적.
  * **산출물**: 위치별 미스매치 효율 저하 곡선 (Mismatch Penalty Curve).
  * **검증 가설**: PAM에 가까울수록 절단 효율이 0에 가깝게 떨어지는 실제 생체 결합 억제 기작을 두 모델이 얼마나 정밀하게 모사하는지 비교.

* **3. 서열 레벨 염기 기여도 비교 (Integrated Gradients)**
  * **원리**: 미분이 가능한 연속 신경망 구간을 대상으로 입력 염기별 기여도 역전파 계산[cite: 2].
  * **수행 방식**:
    * Model A: One-hot CNN+RNN 전체 네트워크에 대해 직접 계산[cite: 2].
    * Model B: 트리에 진입하기 전, 미분 가능한 **'NT 파인튜닝 단독 모델(Phase 4)'의 선형 출력단(Regression Head)**을 대상으로 계산[cite: 1].
  * **산출물**: 36bp 위치별 기여도 막대그래프 및 Sequence Logo 시각화[cite: 2].
  * **검증 가설**: 대규모 사전학습 언어모델(NT) 백본이 기존 CNN+RNN 대비 PAM 및 Seed 영역에 더 날카롭고 명확한 가중치 피크를 형성하는지 입증[cite: 1, 2].

#### [트랙 2] 현재 모델 고유 심층 분석: 이종 융합 타당성 입증

* **1. 물리 피처 기여도 해석 (Tree SHAP)**
  * **원리**: 결정 트리 기반 모델 전용 Shapley Value 알고리즘 적용[cite: 1].
  * **수행 방식**: Model B(XGBoost)의 입력 피처인 $8,960$차원 서열 임베딩과 $4$종 스칼라 물리 피처(MFE, $\Delta G$, Tm, GC) 전체에 대한 SHAP Value 산출[cite: 1].
  * **산출물**: Global SHAP Summary Plot (상위 20개 피처 랭킹) 및 물리 피처 단독 의존도 플롯 (Dependence Plot)[cite: 1].
  * **검증 가설**: 서열 임베딩만으로 도달하지 못한 $\rho \approx 0.80$ 천장을 깨뜨린 주원인이 ViennaRNA/Biopython 기반 물리 피처의 기여 덕분인지 통계적으로 입증[cite: 1].

* **2. 상호작용 시선 추적 (Attention Rollout)**
  * **원리**: NT 트랜스포머 레이어 전반의 어텐션 맵을 재귀적으로 곱하여 토큰 간 글로벌 상호작용 추적.
  * **산출물**: $36 \times 36$ 입력 토큰 간 어텐션 연결 히트맵.
  * **검증 가설**: PAM 부위 토큰이 타겟 DNA 내부 서열과 강한 결합/풀림 상호작용(Attention Score)을 형성하는지 시각화.

### 4. 분석 결과 종합 매핑 및 협업 연계

| 분류 | 분석 기법 | 주요 산출물 | Model A (이전) | Model B (현재) | A(모델링) 피드백 및 C(UI) 활용 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **공통 벤치마크** | **ISM** | $4 \times 36$ 변이 민감도 히트맵 | O[cite: 2] | O[cite: 1] | PAM/Seed 변이 민감도 대조, 특정 염기 변이 시 효율 툴팁 표출 |
| **공통 벤치마크** | **미스매치 곡선** | 위치별 효율 감쇠 라인 차트 | O[cite: 2] | O[cite: 1] | Seed 영역 페널티 비교, 오프타겟 위험도 가이드 제공 |
| **공통 벤치마크** | **Integrated Gradients** | 염기 기여도 Sequence Logo | O[cite: 2] | O (Phase 4 한정)[cite: 1] | 백본별 서열 인식 해상도 비교, 중요 염기 색상 하이라이팅 |
| **현재 모델 전용** | **Tree SHAP** | Summary Plot, 물리 피처 랭킹 | X | O[cite: 1] | 차원 불균형(`colsample_bytree`) 튜닝 지표, '모델 근거' 물리 수치 표 연동[cite: 1] |
| **현재 모델 전용** | **Attention Rollout** | 토큰 간 어텐션 히트맵 | X | O[cite: 1] | 백본 레이어 드롭(경량화) 기준 마련, XAI 심층 분석 탭 연동 |

## 모델 심층 분석 파이프라인 및 세부 구현 명세서 (최종 개정안)

### 1. 파이프라인 전체 아키텍처

```
[Step 1] 데이터 격리 및 모델 인터페이스 표준화
    ├── 10% Independent Testset 원천 격리 (모든 학습·튜닝 배제)[cite: 2]
    ├── Model A (CNN+RNN) & Model B (NT + 4 Thermo + XGBoost) E2E 래퍼 구축[cite: 1, 2]
    └── 원본 예측값 유지 원칙 준수 (성능 비교 시 미보정, 스케일 차이는 시각화에만 활용)
           │
           ▼
[Step 2] 서열 레벨 백본 표현력 비교 (Integrated Gradients)
    ├── Attribution Layer 및 Baseline 명시적 고정 (Embedding-level IG)[cite: 1, 2]
    ├── Model A: One-hot CNN+RNN 전체 대상 vs Model B: NT Phase 4 회귀 모델 대상[cite: 1, 2]
    └── 모델 간 절대 크기 비교 금지 ➔ Sequence 내부 정규화 Attribution 기반 위치별 분포 비교
           │
           ▼
[Step 3] 생물학적 변이 시뮬레이션 (ISM & Mismatch)
    ├── ISM: Absolute ΔScore 및 Relative ΔScore (|WT| ≤ ε 예외 처리 적용)
    └── Mismatch Profiling: Single 전수 조사 + 대표 2~3bp 복합 변이 (생성 규칙 및 Random Seed 고정)
           │
           ▼
[Step 4] Model B 이종 융합 3단계 심층 검증 & 어텐션 분석[cite: 1]
    ├── ① Ablation: 동일 Dev/CV/Seed로 독립 재학습 ➔ Paired Bootstrap 기반 통계 검증[cite: 1, 2]
    ├── ② Tree SHAP: 8,964개 전수 계산 ➔ Top-20 + 물리 4종 분리 + Aggregate Physical 기여도 산출[cite: 1]
    ├── ③ Dependence Plot: 비선형 패턴 추출 (Feature-Response 관계 분석, 생물학적 지식 대조)[cite: 1]
    └── ④ Attention Rollout: Layer/Head 집계, Residual 반영, Special Token 제거, Nucleotide 매핑
           │
           ▼
[Step 5] 정량적 Case Study 선별 및 E2E 결과 리포트 표준화
    ├── Discordant 선정 기준 체계화 (Primary: 사분위수 조건 / Secondary: 개선율 조건 분리)
    ├── Per-sample Physical SHAP 저장 (개별 서열 단위 물리 피처 기여도 직접 추적)[cite: 1]
    └── 대시보드(팀원 3) 및 피드백(팀원 1) 연동 표준 JSON/CSV Export[cite: 1]

```

### 2. 세부 단계별 구현 명세

#### **Step 1: 데이터 격리 및 모델 인터페이스 표준화**

* **데이터셋 격리 원칙**:
* 90% Development Set(5-Fold 교차 검증 적용)과 **10% Independent Testset**을 완전히 분리합니다.


* 10% Independent Testset은 모든 모델 학습, 하이퍼파라미터 튜닝, 특성 선택 과정에서 철저히 배제되며, 최종 평가 및 XAI 분석에만 단 1회 활용합니다.



* **통합 추론 래퍼 (Unified Interface)**:
* `Model_A_Predictor(sequences)`: One-hot 텐서 변환 $\rightarrow$ CNN+RNN 순전파 추론.


* `Model_B_Predictor(sequences)`: 서열 $\rightarrow$ NT 임베딩 추출 $\rightarrow$ 4종 물리 피처(MFE, $\Delta G$, Tm, GC) 실시간 연산 $\rightarrow$ XGBoost 회귀 추론.




* ** 원본 예측값 보정 원칙 **:
* 두 모델의 성능 벤치마크($\rho$, $r$, MAE, MSE) 산출 시 **모델 원본 출력 스케일을 절대 임의로 보정(Calibrate/Rescale)하지 않습니다**.


* 사전 진단을 통해 확인된 모델 간 예측값 스케일 차이는 사후 시각화 정규화(Visualization Normalization) 용도로만 한정하여 사용합니다.



#### **Step 2: 서열 레벨 백본 표현력 비교 (Integrated Gradients)**

* ** Layer 및 Baseline 정의 **:
* **Model A**: One-hot 입력 텐서 구간을 미분 대상으로 지정하고, All-zero One-hot 텐서(`[0, 0, 0, 0]`)를 Baseline으로 고정합니다.


* **Model B**: 트리와 물리 피처가 결합되기 전인 **'NT Phase 4 미세조정 회귀 모델'의 첫 번째 Token Embedding Layer**를 미분 대상으로 지정하며, 토크나이저의 `[PAD]` 또는 `[UNK]` 임베딩 벡터를 Baseline으로 고정합니다.




* ** Sequence 내부 정규화 Attribution 비교 **:
* 서로 다른 모델 간의 Raw Attribution 절대 수치를 1:1로 직접 크기 비교하지 않습니다.
* 서열 내부에서 L1 정규화($\text{Attr}_{\text{norm}} = \frac{\vert{}\text{Attr}_i\vert{}}{\sum_j \vert{}\text{Attr}_j\vert{}}$) 또는 Min-Max 스케일링을 수행한 후, "36bp 서열 내에서 PAM(`NNGRRT`) 및 Seed 영역에 상대적 가중치가 어떻게 분포하는가"의 패턴을 비교합니다.




* **결과 표기**: 리포트에 `Model A: One-hot CNN+RNN (Full)`, `Model B: NT Phase 4 Backbone (Pre-stacking)`으로 명시하여 분석 범위를 한정합니다.



#### **Step 3: 생물학적 변이 시뮬레이션 (ISM & Mismatch)**

* ** ISM (In-silico Saturation Mutagenesis) 예외 처리 **:
* 36bp 전 위치의 1:1 염기 치환 변이체 ($36 \times 3 = 108$개) 생성 및 Model B 물리 피처 실시간 재연산.


* **Absolute $\Delta \text{Score}$**: $\text{Score}_{\text{mutant}} - \text{Score}_{\text{WT}}$
* **Relative $\Delta \text{Score}$**: $\frac{\text{Score}_{\text{mutant}} - \text{Score}_{\text{WT}}}{\vert{}\text{Score}_{\text{WT}}\vert{}}$ 산출.
* **예외 가드레일**: $\vert{}\text{Score}_{\text{WT}}\vert{} \le \epsilon$ ($10^{-4}$)인 경우 분모 폭발을 방지하기 위해 Relative $\Delta \text{Score}$를 계산하지 않고 `NaN` 또는 결측 플래그로 마스킹합니다.




* ** Mismatch Profiling 규칙 및 시드 고정 **:
* **Single Mismatch**: 1~36bp 전 위치에 대해 1bp 변이 전수 조사.
* **2~3bp 복합 Mismatch**: 재현성을 위해 고정된 Random Seed(`seed=42`)를 사용하며, 구획별 생성 규칙을 명확히 정의합니다:
* `Seed 집중 변이`: PAM 인접 1~8bp 영역 내 연속 2bp / 3bp 치환.
* `Distal 집중 변이`: 9~28bp 영역 내 연속 2bp / 3bp 치환.
* `Intermittent (분산) 변이`: Seed 영역 1개 + Distal 영역 1~2개 조합을 사전 정의된 위치 인덱스로 고정 생성.



#### Step 4: Model B 이종 융합 3단계 심층 검증 & 어텐션 분석



**1. [1단계] 성능 기여 인과성 증명 (Ablation Test) )**

* **독립 재학습 프로토콜**:
* `Model B-Embedding`: NT Embedding Only ($8,960$차원)


* `Model B-Physical`: 4 Physical Features Only ($4$차원)


* `Model B-Full`: NT Embedding + Physical ($8,964$차원)


* 위 3개 모델은 **동일한 90% Development Set, 동일한 5-Fold 분할, 동일한 Random Seed 및 XGBoost 하이퍼파라미터 프로토콜**로 각각 독립 재학습합니다.




* **통계적 검증**: 격리된 10% Independent Testset에 대해 추론하고, 성능 지표($\Delta \rho$, $\Delta \text{MSE}$)의 통계적 유의성을 Paired Bootstrap (반복수 1,000회, 95% 신뢰구간)으로 검정합니다.



**2. [2단계] 피처 활용도 규명 (Tree SHAP) **

* **산출 및 시각화 분리**:
* 전체 $8,964$개 피처에 대해 Tree SHAP Value를 전수 연산합니다.


* 대시보드 렌더링 시 **Top-20 서열 임베딩 피처**와 4종 물리 피처(MFE, $\Delta G$, Tm, GC)를 별도의 시각화 블록으로 분리합니다.




* **Aggregate Physical SHAP Contribution**:
* 4개 물리 피처의 SHAP 절대값을 합산($\sum_{i \in \text{phys}} \vert{}\text{SHAP}_i\vert{}$)하여 전체 feature contribution 대비 물리 피처 군집의 순수 기여 비율을 도출합니다.



**3. [3단계] 비선형 작용 방향성 추적 (SHAP Dependence Plot) (반영 완료)**

* **해석 가드레일**:
* Dependence Plot은 모델이 학습한 피처-응답 간 관계(Feature-Response Relationship)를 나타내며, 생물학적 인과관계를 직접 입증하는 것이 아님을 명시합니다.


* **생물학적 지식 대조**:
* 도출된 비선형 곡선(예: RNAduplex $\Delta G$ 안정화 구간에 따른 SHAP 상승, 과도한 2차 구조 형성 시 페널티 부여 등)이 기지의 CRISPR 분자생물학 메커니즘과 정성적으로 부합하는지 비교 검토합니다.





**4. [어텐션 분석] 상호작용 시선 추적 (Attention Rollout) **

* **수학적 연산 및 전처리 규칙**:
* **Layer/Head Aggregation**: 각 레이어에서 Multi-head Attention 행렬을 평균(Mean) 풀링합니다.
* **Residual Connection 반영**: 정보 흐름 유지를 위해 단위 행렬을 합산하고 정규화합니다: $\tilde{A} = 0.5A + 0.5I$.
* **Special Token 제거**: `[CLS]`, `[SEP]` 등 특수 토큰 행/열을 제거한 후 재정규화합니다.
* **Token-to-Nucleotide Mapping**: NT 토크나이저의 k-mer/토큰 경계를 파싱하여 최종 산출물을 $36 \times 36$ DNA 염기 서열 좌표계로 투영합니다.


* **해석 가드레일**: 산출된 결과는 '모델 내부의 정보 의존도(Information Dependency)'이며, DNA 풀림이나 결합의 물리적 직접 증거로 과대 해석하지 않습니다.

#### **Step 5: 정량적 Case Study 선별 및 E2E 결과 리포트 표준화**

* ** Discordant 선정 기준 이원화 **:
* 잔차 정의: $e_A = \vert{}y - \hat{y}_A\vert{}$, $e_B = \vert{}y - \hat{y}_B\vert{}$
* **Primary 기준 (엄격한 사분위수 분리)**:

$$e_A \ge Q_{75}(e_A) \quad \text{AND} \quad e_B \le Q_{25}(e_B)$$


* **Secondary 기준 (상대적 개선율)**:

$$\frac{e_A - e_B}{e_A} \ge 0.5 \quad \left(\text{단, } e_A \ge \text{Median}(e_A)\right)$$


* Primary 조건을 우선 만족하는 표본을 선별하고, 케이스 수가 부족할 경우에만 보조적으로 Secondary 기준을 적용하여 표본의 임의성을 배제합니다.


* ** Per-sample Physical SHAP 추적 **:
* 선별된 개별 Discordant 샘플에 대해 $4$종 물리 피처의 개별 SHAP 값($\text{SHAP}_{\text{MFE}}, \text{SHAP}_{\Delta G}, \text{SHAP}_{\text{Tm}}, \text{SHAP}_{\text{GC}}$)을 함께 저장합니다.


* "Model A가 놓친 오차를 Model B의 특정 물리 피처(예: $\Delta G$의 음의 보정)가 얼마나 정답 방향으로 밀어주었는가"를 정량적으로 직접 입증합니다.




* **표준 Export 스키마 (JSON)**:
```json
{
  "case_id": "DISCORDANT_P01",
  "sequence": "ACTG...NNGRRT",
  "true_score": 0.82,
  "model_a": {"pred_raw": 0.58, "error": 0.24},
  "model_b": {"pred_raw": 0.80, "error": 0.02},
  "per_sample_physical_shap": {
    "mfe": 0.041,
    "dg": 0.078,
    "tm": -0.005,
    "gc": 0.012,
    "aggregate_physical_contribution": 0.136
  },
  "ism": {
    "absolute_delta": [[...]],
    "relative_delta": [[...]],
    "zero_masked_indices": []
  },
  "mismatch": {
    "single_mismatch": [...],
    "representative_seed_distal": {...}
  },
  "integrated_gradients": {
    "model_a_norm_attr": [...],
    "model_b_phase4_norm_attr": [...]
  },
  "attention_rollout": {
    "raw_token_dim": 12,
    "nucleotide_mapped_36x36": [[...]]
  }
}
```
---

# Test Log

* 2026-07-21 : [rosetta test1](../tree/3D_simulation/rosetta_test.ipynb)
* 2026-07-22 : [rosetta test2](../tree/3D_simulation/rosetta_test2.ipynb)
* 2026-07-22 : [rosetta test3](../tree/3D_simulation/rosetta_test3.ipynb)
* 2026-07-29 : [DNABERT test1](../tree/3D_simulation/DNABERT_Data_preprocessing.ipynb)
* 2026-07-29 : [DNABERT test2](../tree/3D_simulation/DNABERT_base_model.ipynb)
* 2026-08-03 : [Nucleotide Transformer test1](../tree/3D_simulation/nucleotide_model_test.ipynb)
* 2026-08-03 : [Nucleotide Transformer test2](../tree/3D_simulation/NT_SaCas9_model_test.ipynb)
* 2026-08-07 : [Feature Stacking Test](../tree/3D_simulation/Feature_Stacking_Test.ipynb)
