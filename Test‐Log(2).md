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