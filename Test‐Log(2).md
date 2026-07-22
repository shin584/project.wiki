# 목차
 - [Rosetta Test](#Rosetta-test)
 - [Test Log](#테스트-로그)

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

# 테스트 로그
* 2026-07-21 : [rosetta test1](../tree/3D_simulation/rosetta_test.ipynb)
* 2026-07-22 : [rosetta test2](../tree/3D_simulation/rosetta_test2.ipynb)