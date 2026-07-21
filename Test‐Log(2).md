# 목차
 - [Rosetta Test](#Rosetta-test)

# Rosetta test
## 프로젝트 목표 및 가설
* 목표 : SpCas9 단백질과 타겟 DNA 간의 상호작용(특히 PAM 서열 파괴에 따른 영향)을 정량적으로 평가하여, 멀티모달 딥러닝(DNABERT) 모델 학습을 위한 고품질 구조/에너지 피처(Feature)를 추출.

* 가설 증명(PoC) : AI 구조 예측 모델(AlphaFold3, Chai-1)이 억지로 생성한 '거짓 결합(Hallucination)' 구조를, PRODIGY-DNA(거리 기반)가 아닌 PyRosetta(물리력 기반)의 원자 간 척력 점수(fa_rep)를 통해 걸러낼 수 있다.

## 인프라 및 파이프라인 최적화 전략
학교 서버의 강력한 연산력(RTX 4090, i7-13700K)을 활용하되, 제한된 스토리지(25GB) 문제를 극복하기 위한 On-the-fly 데이터 처리 파이프라인 설계.

## 구조 생성
AlphaFold3 / Chai-1을 이용해 .cif 3D 구조 파일 생성.

## 스코어링
PyRosetta로 Total Score, fa_rep(척력), fa_elec(정전기력) 등 주요 에너지 값 추출.

* 즉시 삭제
추출 완료 직후 용량을 차지하는 무거운 .cif 원본 파일을 파이썬 스크립트 상에서 즉시 삭제(os.remove).

* 경량화 보관
스코어 데이터만 CSV 등 가벼운 표 형태로 누적 저장하여 딥러닝 모델의 입력 피처로 활용.

## PyRosetta 스코어링 핵심 지표
전체 구조 점수(Global Score)의 노이즈를 배제하고, PAM 서열 변이에 따른 미세한 물리적 충돌(Steric Clash)을 감지하기 위한 핵심 지표 설정.

* Total Score : 총 구조 에너지 점수. 정상 서열 대비 열역학적 불안정성 상승 확인 (음수 지향).

* fa_rep : 원자 간 반데르발스 척력 (입체 장애). 가장 중요한 지표. 돌연변이 적용 시 비정상적인 수치 폭발(Spike) 확인.

* fa_elec : 정전기력 점수. 수소결합 및 정전기적 인력/척력 변화 확인.

## 트러블슈팅 및 서열 입력값 보정 (Data Debugging)
초기 테스트에서 발생한 논리적 오류들을 수정하고 완벽한 통제 변인을 설정함.

* 가이드 RNA 일치화 : 타겟 DNA(Target Strand) 서열 20bp와 가이드 RNA(Spacer)의 상보성이 완벽히 일치하도록 수정하여 Off-target 노이즈 제거.

* 완전한 단백질 서열 사용 : 잘려나간 반쪽짜리 서열(847 아미노산)로 인해 발생하는 구조적 붕괴를 막기 위해, REC Lobe가 포함된 야생형 SpCas9 전체 서열(1,368 아미노산)로 교체.

* Colab 환경 세팅 우회 : PyRosetta 설치 시 발생한 Conda 경로 충돌 및 인증서(SSL) 에러를 우회하기 위해, 존스 홉킨스 대학 메인 서버에서 .whl 파일을 직접 다운로드(wget --no-check-certificate)하여 다이렉트 설치 완료.

## 최종 PoC(개념 증명) 1:1 비교 시뮬레이션 세팅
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

## test1 결과 분석
### 점수가 비현실적으로 높게 나오고 WT와 MT의 결과가 예상과 완전히 반대로 나옴
* AlphaFold3의 '미세 충돌(Micro-clashes)'
AlphaFold3나 Chai-1은 딥러닝 기반 모델이므로, 원자를 배치할 때 엄격한 물리학 법칙(Lennard-Jones 방정식)을 계산해서 넣는 것이 아니라 '학습된 패턴'에 따라 적당한 위치에 그려 넣습니다.
눈으로 볼 때는 완벽해 보이지만, 실제 원자 단위에서는 원자끼리 0.1~0.2Å(옹스트롬) 정도 미세하게 파고들어 겹쳐있는 상태입니다. Rosetta는 0.1Å만 겹쳐도 "원자가 충돌해 폭발하고 있다!"고 판단하여 fa_rep 점수에 수천, 수만 점의 페널티를 매겨버립니다.

* 점수가 반대로 뒤집힌 이유 (Tighter Packing)
AlphaFold3는 자연계에 존재하는 정상적인 SpCas9(WT) 구조를 학습 데이터에서 수없이 많이 보았습니다. 그래서 WT 서열을 주면 아주 빽빽하고 밀도 있게(Tight) 결합한 상태로 원자들을 구겨 넣습니다.
반면, 한 번도 본 적 없는 돌연변이(PAM 파괴) 구조를 예측할 때는 확신이 떨어져서 원자들을 약간 헐렁하게 배치합니다.
결과적으로 더 빽빽하게 잘 결합된 WT 구조일수록 미세 충돌(Micro-clashes)이 더 많이 발생하여 Rosetta 점수(척력)가 비정상적으로 높게 나오는 역설적인 상황이 발생한 것입니다.

* 전체 점수(Global Score)의 노이즈
Cas9은 1,368개의 아미노산으로 이루어진 초거대 단백질입니다. 지금 확인하신 점수는 단백질 '전체'에서 발생한 충돌 점수를 모두 합친 값입니다. PAM 서열 부위(고작 3bp)에서 발생하는 미세한 척력 차이는, 단백질 반대편에서 발생한 거대한 척력 노이즈에 완전히 파묻혀 버린 상태입니다.

### 개선안
* 구조 완화 (Relaxation / Minimization): Rosetta의 MinMover 등을 이용해 단백질 뼈대를 살짝 흔들어주어 겹쳐있는 원자들의 미세 충돌을 물리적으로 해소해 주어야 합니다. (구겨진 종이를 쫙 펴주는 작업)

* 계면 점수만 추출 (Interface Scoring): 1,368개 전체 아미노산의 점수를 보는 것이 아니라, 타겟 DNA 가닥과 맞닿아 있는 '결합 계면'의 상호작용 점수만 분리해서 계산해야 합니다.

## 테스트 로그
* 2026-07-21 : [rosetta test1](../tree/3D_simulation/rosetta_test.ipynb)