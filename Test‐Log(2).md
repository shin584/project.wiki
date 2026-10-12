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



## [최종 확정판] SaCas9 모델 심층 분석 및 XAI 비교 검증 계획서(구현용)

### 1. 파이프라인 전체 아키텍처

```markdown

[Step 1] 데이터 격리 및 모델 인터페이스 표준화
├── 10% Independent Testset (515개) 원천 격리 (모든 학습·튜닝 배제, SHA256 검증)
├── ID 체계 분리: sample_id (0~514) ↔ original_id (원본 행 번호) 매핑
├── Model A (CNN+RNN) & Model B (NT + 4 Thermo + XGBoost) E2E 래퍼 구축
└── 원본 예측값 유지 원칙 준수 (성능 비교 시 미보정, 스케일 차이는 시각화에만 활용)
│
▼
[Step 2] 서열 레벨 백본 표현력 비교 (Integrated Gradients)
├── Model A: One-hot 입력 레이어 대상 역전파 (Baseline: All-zero One-hot)
├── Model B: NT Phase 4 회귀 모델의 (batch, 7, 1280) Token Embedding 대상 역전파
│            (사전 Forward/Shape 검증 필수, Baseline: Zero Embedding Vector 고정)
└── 6-mer 토큰 attribution의 6bp 균등 배분(Deterministic Projection) 가정 명시
➔ Sequence 내부 L1 정규화 기반 PAM(NNGRRT) 및 Seed 상대 분포 비교
│
▼
[Step 3] 생물학적 변이 시뮬레이션 (ISM & Mismatch)
├── ISM: 108개 변이 전수 생성 (Model B 변이마다 물리 피처 실시간 재연산)
│        ism_delta: (515, 36, 3) 저장 (사전식 alternative base 고정)
│        Relative ΔScore 산출 시 |WT| ≤ 10^-4 NaN 마스킹 처리
└── Mismatch Profiling:
├── Single: mismatch_single_delta (515, 36, 3) + mismatch_single_min (515, 36)
└── Complex: random_seed=42 기반 고정 15개 시나리오 ➔ mismatch_complex (515, 15)
(mutation_id, positions, ref, alt, region 메타데이터 동봉)
│
▼
[Step 4] Model B 이종 융합 3단계 심층 검증 & 어텐션 분석
├── ① Ablation: NT Only vs Physical Only vs Full (동일 Dev/CV/Seed 독립 재학습)
│               ➔ Paired Bootstrap (1,000회, 95% CI) 기반 통계적 유의성 검증
├── ② Tree SHAP: 8,964개 전수 계산 ➔ Top-20 + 물리 4종 분리 + Aggregate Physical 기여도 산출
├── ③ Dependence Plot: 물리 피처 4종 비선형 패턴 추출 (Feature-Response 관계 분석)
└── ④ Attention Rollout: 0.5A + 0.5I 적용 후 Row-normalization 수행
Special Token 제거 및 서열 매핑 (Information Dependency 규정)
│
▼
[Step 5] 정량적 Case Study 선별 및 E2E 결과 리포트 표준화
├── 케이스 선별: Primary Discordant(우선) ➔ 부족 시 Secondary로 보충 (상위 5개)
│                Concordant (상위 5개) ➔ 총 10개 대표 Case 심층 분석
├── Per-sample Physical SHAP 저장 (물리 피처의 예측값 이동 기여 방향 서술)
└── 아티팩트 분리 Export:
├── model_analysis_arrays.npz (전체 515개 다차원 텐서)
└── model_analysis_summary.json (표준 Export 스키마 준수)

```

---

### 2. 테스트 개요 및 고정 아키텍처 규격

* **공통 평가 데이터셋**: 전체 SaCas9 5,145개 데이터 중 5-Fold CV에서 완전 격리된 **10% Independent Testset (515개 서열, SHA256 체크섬 검증)**[cite: 2].
  * **ID 체계 분리**: 데이터 누수 방지 및 추적성 확보를 위해 `test_metadata.csv` 내에 **`sample_id` (Testset 내부 고정 인덱스 0~514)**와 **`original_id` (원본 데이터의 기존 고유 행 번호/ID)**, **`sequence_hash`**를 명확히 구분하여 보존.
* **대상 모델 및 파이프라인 규격**:
  * **Model A (이전 모델)**: $36\text{bp} \times 4$ One-hot $\rightarrow$ CNN+RNN $\rightarrow$ 절단 효율 예측[cite: 2].
  * **Model B (현재 융합 모델)**:
    * $36\text{bp}$ 서열 $\rightarrow$ 6-mer Tokenizer $\rightarrow$ `[CLS]` 포함 **$7\text{ tokens} \times 1,280\text{ hidden} = 8,960\text{차원}$** Flattened 임베딩[cite: 1].
    * $+$ ViennaRNA/Biopython 기반 **$4\text{종 물리 피처}$** (MFE, RNAduplex $\Delta G$, Tm, GC Content)[cite: 1].
    * $=$ **총 $8,964\text{차원}$ 피처 세트 $\rightarrow$ XGBoost Regressor** $\rightarrow$ 절단 효율 예측[cite: 1].
* **원본 예측값 유지 원칙**: 성능 비교 지표($\rho$, $r$, MAE, MSE) 산출 시 두 모델의 예측 스케일을 임의로 보정하지 않음 (시각화 정규화에만 제한적 활용)[cite: 1, 2].

---

### 3. 세부 검증 단계별 명세

#### [Step 1] 데이터 격리 및 모델 인터페이스 표준화
* **데이터셋 격리**: 515개 고정 Testset 로드 및 SHA256 해시 검증을 통해 데이터 누수 원천 차단[cite: 2].
* **통합 추론 래퍼 구축**:
  * `Model_A_Predictor(sequences)`: One-hot 인코딩 $\rightarrow$ CNN+RNN 순전파 추론[cite: 2].
  * `Model_B_Predictor(sequences)`: 서열 $\rightarrow$ NT 임베딩 추출 $\rightarrow$ 4종 물리 피처 실시간 연산 $\rightarrow$ XGBoost 회귀 추론[cite: 1].
* **스케일 점검**: 두 모델의 예측값 분포를 사전 진단하되, 지표 계산 시 스케일 보정 없이 원본 값 유지[cite: 1, 2].

#### [Step 2] 서열 레벨 백본 표현력 비교 (Integrated Gradients)
* **Model A IG**: One-hot 입력 레이어 대상 역전파, Baseline은 All-zero One-hot 텐서(`[0, 0, 0, 0]`)[cite: 2].
* **Model B IG 구조 검증 및 Baseline 고정**:
  * **사전 검증 제약 조건**: IG 실행 전 NT Phase 4 회귀 헤드 모델의 실제 Forward 구조와 Embedding Tensor Shape을 검사하여, **`(batch, 7, 1280)` Continuous Embedding 텐서를 Attribution 대상으로 직접 사용할 수 있음을 사전에 검증(Assertion)**함[cite: 1].
  * 토큰 ID에 직접 그래디언트를 적용하거나 임의의 중간 Hidden Layer를 선택하지 않으며, 검증 실패 시 오류를 발생시키고 실행을 중단.
  * **Baseline**: 사전 검증된 **Zero Embedding Vector ($7 \times 1,280$ 영텐서)**를 고정 reference로 주입.
* **염기 단위 투영 가정**:
  * 6-mer 토큰 단위 attribution을 36bp 서열로 매핑할 때, **각 토큰이 관할하는 6개 염기에 균등 분배하는 결정론적 투영(Deterministic Projection Rule)을 분석 가정으로 채택**하며, 이는 모델이 개별 뉴클레오타이드를 독립적으로 인지한 절대적 증거가 아님을 명시.
* **분석 방식**: 절대 수치 비교를 배제하고, 서열 내부 L1 정규화 Attribution 기반 위치별(특히 PAM `NNGRRT` 및 Seed 1~8bp) 상대 분포를 1:1 대조[cite: 2].

#### [Step 3] 생물학적 변이 시뮬레이션 (ISM & Mismatch)
* **인실리코 포화 돌연변이 (ISM)**:
  * $36\text{bp} \times 3\text{개 대립 염기} = 108\text{개 변이체}$ 전수 생성 (Model B는 변이마다 물리 피처 재계산)[cite: 1, 2].
  * **대립 염기 순서 고정**: `['A', 'C', 'G', 'T']` 중 WT를 제외한 사전식 순서(`sorted(list({'A','C','G','T'} - {WT}))`)로 인덱싱.
  * **배열 저장 규격**: `ism_delta: (515, 36, 3)` (Axis 0: 샘플 0~514, Axis 1: 위치 0~35, Axis 2: 사전식 alternative base 3개).
  * **Relative $\Delta \text{Score}$ 가드레일**: $|\text{Score}_{\text{WT}}| \le 10^{-4}$인 경우 분모 폭발을 막기 위해 계산에서 제외하고 NaN 마스킹 처리.
* **Single Mismatch 명확화**:
  * **원본 데이터 보존**: `mismatch_single_delta: (515, 36, 3)` (3개 치환 정보 완전 보존).
  * **대표값 단일화**: 요약 데이터는 최악의 효율 저하를 나타내는 **`mismatch_single_min: (515, 36)` (3개 치환 중 Min 집계)** 하나만을 명확히 산출하여 축 모호성 제거.
* **대표 복합 Mismatch ($M=15$ 시나리오 고정)**:
  * `random_seed=42` 기반 고정 시나리오 총 15개(Seed 5개 + Distal 5개 + Intermittent 5개) 적용.
  * 결과 배열 `mismatch_complex: (515, 15)`와 함께 각 인덱스의 `mutation_id`, `positions`, `ref_bases`, `alt_bases`, `region` 메타데이터 JSON 동봉.

#### [Step 4] Model B 이종 융합 3단계 심층 검증 & 어텐션 분석
* **① Physical Feature Ablation Test**:
  * `Model B-Embedding (8,960d)`, `Model B-Physical (4d)`, `Model B-Full (8,964d)` 3종 모델을 동일 Dev Set, 동일 5-Fold CV, 동일 Seed, 동일 XGBoost 프로토콜로 각각 독립 재학습[cite: 1, 2].
  * 515개 Testset에 대해 **동일 샘플 페어 기반 Paired Bootstrap (1,000회, 95% CI)**을 수행하여 통계적 유의성 검증[cite: 1, 2].
* **② Tree SHAP 기여도 산출**:
  * 8,964개 전체 피처 대상 Tree SHAP 연산 후, Top-20 서열 임베딩과 4개 물리 피처를 시각화에서 명시적 분리[cite: 1].
  * `Aggregate Physical SHAP Contribution`($\sum_{i \in \text{phys}} |\text{SHAP}_i|$)을 산출하여 물리 군집의 총 기여 비율 도출.
* **③ SHAP Dependence Plot 및 해석 가드레일**:
  * 4개 물리 피처에 대해 `Feature Value vs SHAP Value` 산점도 도출[cite: 1].
  * 피처-응답 간 비선형 패턴(Feature-Response Relationship)이 기지의 CRISPR 분자생물학 지식과 정성적으로 부합하는지 검토하는 것으로 한정.
* **④ Attention Rollout 연산 순서 고정**:
  * **연산 순서 고정 규칙**: Raw Attention Matrix $A$에 대해 **$\tilde{A} = 0.5A + 0.5I$를 먼저 적용한 후 Row-normalization을 수행**하며, 이 순서를 모든 분석에서 고정 적용.
  * Special Token(`[CLS]`) 제거 후 서열 좌표계 매핑.
  * 최종 결과는 '모델 내부 정보 의존도(Information Dependency)'로 엄밀히 규정.

#### [Step 5] 정량적 Case Study 선별 및 아티팩트 Export
* **케이스 선별 및 Secondary 목적 확정**:
  * 잔차 정의: $e_A = |y - \hat{y}_A|$, $e_B = |y - \hat{y}_B|$
  * **Primary Discordant (우선 선별군)**: $e_A \ge Q_{75}(e_A) \quad \text{AND} \quad e_B \le Q_{25}(e_B)$
  * **Secondary Discordant (후보군 확장용)**: $\frac{e_A - e_B}{e_A} \ge 0.5 \quad \left(\text{단, } e_A \ge \text{Median}(e_A)\right)$
    * *적용 규칙*: Primary Discordant 조건을 만족하는 표본에서 상위 5개를 우선 선정하되, **Primary 대상이 5개 미만일 경우에 한해 Secondary Discordant에서 부족분을 순차 보충**함.
  * **Concordant (공통 예측 일치군)**: $e_A \le Q_{25}(e_A) \quad \text{AND} \quad e_B \le Q_{25}(e_B)$ (상위 5개 선정).
* **심층 분석 대상 샘플 상한선**: Discordant 5개 + Concordant 5개 = **총 10개 대표 Case** 한정.
* **Per-sample Physical SHAP 저장 및 해석**:
  * 개별 샘플 단위 물리 피처의 SHAP 기여도를 저장하고, "물리 피처의 SHAP contribution이 Model B의 예측값을 실제 정답 방향으로 이동시키는 데 긍정적으로 기여했다"로 기술[cite: 1].

---

### 4. 표준 Export 스키마 (`model_analysis_summary.json`)

대용량 다차원 배열은 `model_analysis_arrays.npz`로 분리 저장하고, 메타데이터 및 대표 10개 Case Study 데이터는 다음 표준 JSON 스키마 규격으로 `model_analysis_summary.json`에 저장합니다.

```json
{
  "metadata": {
    "testset_version": "SaCas9_v4_independent_10pct",
    "total_samples": 515,
    "sha256_checksum": "a3f8c2...e91b",
    "model_b_architecture": {
      "tokenizer": "6-mer",
      "tokens": 7,
      "hidden_dim": 1280,
      "flattened_dim": 8960,
      "physical_dim": 4,
      "total_feature_dim": 8964
    },
    "array_axis_definitions": {
      "ism_delta": ["sample_id (0~514)", "position (0~35)", "alternative_base (lexicographical 3 bases)"],
      "mismatch_single_delta": ["sample_id (0~514)", "position (0~35)", "alternative_base (3 bases)"],
      "mismatch_single_min": ["sample_id (0~514)", "position (0~35)"],
      "mismatch_complex": ["sample_id (0~514)", "scenario_id (0~14)"]
    }
  },
  "global_evaluation": {
    "ablation_results": {
      "embedding_only": {"spearman": 0.7712, "pearson": 0.7820, "mae": 0.1190, "mse": 0.0225},
      "physical_only": {"spearman": 0.5120, "pearson": 0.5240, "mae": 0.1580, "mse": 0.0380},
      "full_model": {"spearman": 0.7981, "pearson": 0.8090, "mae": 0.1088, "mse": 0.0196},
      "paired_bootstrap_95ci": {
        "delta_spearman": [0.0182, 0.0354],
        "delta_mse": [-0.0041, -0.0018]
      }
    },
    "aggregate_physical_shap_contribution_ratio": 0.0842
  },
  "complex_mismatch_metadata": [
    {
      "scenario_index": 0,
      "mutation_id": "seed_consecutive_2bp_pos1_2",
      "region": "Seed",
      "positions": [1, 2],
      "description": "PAM adjacent consecutive 2bp mismatch"
    }
  ],
  "case_studies": [
    {
      "case_id": "DISCORDANT_P01",
      "sample_id": 42,
      "original_id": 418,
      "sequence": "GCTAGCTAGCTAGCTAGCTAGCTAGCTANNGRRT",
      "true_score": 0.8200,
      "model_a": {
        "pred_raw": 0.5800,
        "error": 0.2400
      },
      "model_b": {
        "pred_raw": 0.8010,
        "error": 0.0190
      },
      "case_type": "Primary Discordant",
      "per_sample_physical_values": {
        "mfe": -12.4,
        "dg": -28.6,
        "tm": 68.5,
        "gc": 55.5
      },
      "per_sample_physical_shap": {
        "mfe": 0.0412,
        "dg": 0.0785,
        "tm": -0.0051,
        "gc": 0.0120,
        "interpretation": "Physical features SHAP contribution positively shifted Model B prediction towards ground truth"
      },
      "integrated_gradients": {
        "model_a_norm_attr_36bp": [0.012, 0.015, 0.085],
        "model_b_phase4_projected_norm_attr_36bp": [0.008, 0.009, 0.124]
      },
      "attention_rollout": {
        "token_matrix_dim": [7, 7],
        "projected_nucleotide_matrix_dim": [36, 36],
        "note": "Represents internal information dependency, not physical cleavage proof"
      }
    }
  ]
}

```

## SaCas9 모델 분석 중 기존 모델과 NT모델 테스트셋 불일치 발견
XAI 분석(xai_test/)에서 기존에 체크인돼 있던 train/val/test.csv가 현재 seed=42 Testset 기준과 불일치함을 발견 — Testset 고유 서열 464개 중 460개가 train.csv에 존재(사실상 전량 누수). 
대응:
- test_dataset_verifier.compute_split_indices()를 단일 기준으로 삼아 seed=42 torch.randperm의 뒤 10%를 Testset으로 고정, SHA-256으로 서열 동일성 검증.
- dev_split.build_dev_split()이 **같은 permutation의 앞 90%**에서 train/val을 재구성 → 사후 필터링 없이 구조적으로 Testset과 분리 (val은 Testset과 동일한 514행).

## 물리 피처의 영향 분석

| 모델 | 특성(Features) | Spearman | Pearson | MAE | MSE |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Embedding-only** | NT 임베딩 (8,960차원) | 0.8427 | 0.8573 | 0.0929 | 0.01425 |
| **Physical-only** | 4가지 물리적 특성 | 0.7479 | 0.7568 | 0.1287 | 0.02384 |
| **Full** | 둘 다 사용 (8,964차원) | 0.8447 | 0.8588 | 0.0933 | 0.01416 |

아래의 95% 신뢰구간은 페어드 부트스트랩(Paired Bootstrap) 검정 결과입니다:
- **Full vs Physical-only**: ΔSpearman 구간은 +0.071 ~ +0.124이며, ΔMSE 구간은 −0.0117 ~ −0.0077입니다. 두 구간 모두 0을 포함하지 않으므로, Full 모델이 4가지 물리적 특성만 단독으로 사용한 모델보다 확실히 우수합니다.
- **Full vs Embedding-only**: ΔSpearman 구간은 −0.0009 ~ +0.0050이며, ΔMSE 구간은 −0.00025 ~ +0.00008입니다. 두 구간 모두 0을 포함하므로, 임베딩에 물리적 특성을 추가하는 것은 유의미한 성능 향상을 가져오지 못합니다.

추가적인 두 가지 시사점:
- 4가지 물리적 특성만으로도 Spearman 약 0.75에 도달하며, 이는 꽤 준수한 성능입니다.
- 요약 파일에 따르면 Full 모델의 전체 SHAP 기여도 중 물리적 특성이 차지하는 비중은 약 0.012%에 불과합니다(`aggregate_physical_shap_contribution_ratio = 1.17e-4`). 이는 위의 결과와 잘 부합합니다. 즉, 임베딩이 존재하는 환경에서 모델은 물리적 특성을 거의 활용하지 않습니다.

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
