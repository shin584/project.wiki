# 목차
 - [데이터셋 출처](#데이터셋-출처)
 - [서열 포멧](#서열-포멧)
 - [스케폴드 서열](#스케폴드-서열)
 - [시뮬레이션 모델 리서치](#시뮬레이션-모델-리서치)
 - [3D 결합 에너지 파싱을 위한 외부 분석 툴 리서치](#3D-결합-에너지-파싱을-위한-외부-분석-툴-리서치)
 - [DNABERT-2 언어 모델의 가중치를 활용한 전이학습](#DNABERT-2-언어-모델의-가중치를-활용한-전이학습)
 - [SaCas9 원시 데이터 분석 및 전처리 타당성 검토](#SaCas9-원시-데이터-분석-및-전처리-타당성-검토)

# 데이터셋 출처
## SpCas9 데이터
kim_2020_table_s8.xlsx
Prediction of the sequence-specific cleavage activity of Cas9 variants - 2020년 연세대학교 김형범 교수 연구팀이 Nature Biotechnology에 발표한 논문
Nahye Kim, Hui Kwon Kim, Sungtae Lee, Jung Hwa Seo, Jae Woo Choi, Jinman Park, Seonwoo Min, Sungroh Yoon, Sung-Rae Cho & Hyongbum Henry Kim 
https://www.nature.com/articles/s41587-020-0537-9

## SpCas12a 데이터
kim_2018_cas12a_dataset.xlsx
Deep learning improves prediction of CRISPR–Cpf1 guide RNA activity - 2018년 연세대학교 김형범 교수 연구팀이 Nature Biotechnology에 발표한 논문
Hui Kwon Kim, Seonwoo Min, Myungjae Song, Soobin Jung, Jae Woo Choi, Younggwang Kim, Sangeun Lee, Sungroh Yoon & Hyongbum (Henry) Kim 
https://www.nature.com/articles/nbt.4061

## SaCas9 데이터
Supplementary_Table_1_Saureus_model_input.csv
Orthologous CRISPR–Cas9 enzymes for combinatorial genetic screens - 2018년 미국 브로드 연구소 연구팀이 Nature Biotechnology에 발표한 논문
Fadi J Najm, Christine Strand, Katherine F Donovan, Mudra Hegde, Kendall R Sanson, Emma W Vaimberg, Meagan E Sullender, Ella Hartenian, Zohra Kalani, Nicolo Fusi, Jennifer Listgarten, Scott T Younger, Bradley E Bernstein, David E Root & John G Doench 
https://www.nature.com/articles/nbt.4048

--- 

# 서열 포멧
## SpCas9 학습 데이터의 서열 포맷 
4 nt left neighboring sequence + 20 nt protospacer + 3 nt PAM+ 3nt right neighboring sequence (총 30bp)


## SpCas12a 학습 데이터의 서열 포맷 
4 nt left neighboring sequence + 4nt PAM + 23 nt protospacer + 3nt right neighboring sequence (총 34 bp)


## SaCas9 학습 데이터의 서열 포맷
4 nt left neighboring sequence + 21nt protospacer + 6nt PAM + 5nt right neighboring sequence (총 36bp)

--- 
# 스케폴드 서열

## AsCpf1 (Cas12a) crRNA Direct Repeat 서열

* **논문:** Deep learning improves prediction of CRISPR–Cpf1 guide RNA activity (Kim et al., 2018)
* **링크:** [https://www.nature.com/articles/nbt.4061](https://www.nature.com/articles/nbt.4061)
* **서열:** `UAAUUUCUACUAAGUGUAGAU` (21nt)
* **특징:** Cpf1(Cas12a)은 Cas9과 달리 tracrRNA가 필요하지 않으며, 타겟을 인식하는 스페이서(Spacer) 서열 앞(5' 방향)에 위와 같은 짧은 Direct Repeat(DR) 서열이 스캐폴드 역할을 하여 결합합니다.

## SpCas9 variants sgRNA 스캐폴드 서열

* **논문:** Prediction of the sequence-specific cleavage activity of Cas9 variants (Kim et al., 2020)
* **링크:** [https://www.nature.com/articles/s41587-020-0537-9](https://www.nature.com/articles/s41587-020-0537-9)
* **서열:** `GUUUUAGAGCUAGAAAUAGCAAGUUAAAAUAAGGCUAGUCCGUUAUCAACUUGAAAAAGUGGCACCGAGUCGGUGCUUUU`
* **특징:** 13종의 SpCas9 변이체 스크리닝을 위해 보편적으로 사용되는 표준 SpCas9 sgRNA 스캐폴드입니다. 타겟을 인식하는 20bp 스페이서 서열 뒤(3' 방향)에 결합합니다.

## SaCas9 sgRNA 스캐폴드 서열

* **논문:** Orthologous CRISPR–Cas9 enzymes for combinatorial genetic screens (Najm et al., 2018)
* **링크:** [https://www.nature.com/articles/nbt.4048](https://www.nature.com/articles/nbt.4048)
* **서열:** `GUUUUAGUACUCUGUAAUGAAAAUUACAGAAUCUACUAAAACAAGGCAAAAUGCCGUGUUUAUCUCGUCAACUUGUUGGCGAGAUUUUU`
* **특징:** 포도상구균(Staphylococcus aureus) 유래 Cas9에 특화된 스캐폴드 서열로, SpCas9과 직교성(Orthogonality)을 가져 서로 간섭하지 않습니다. 마찬가지로 타겟 스페이서 서열 뒤(3' 방향)에 결합합니다.
•	특징: 포도상구균(Staphylococcus aureus) 유래 Cas9에 특화된 스캐폴드 서열로, SpCas9과 직교성(Orthogonality)을 가져 서로 간섭하지 않습니다. 마찬가지로 타겟 스페이서 서열 **뒤(3' 방향)**에 결합합니다.

---


# 시뮬레이션 모델 리서치

## 1. 요구 조건

* **예측 범위:** 단백질뿐만 아니라 핵산의 3차원 구조 예측도 가능해야 함.
* **구동 환경:** 지정된 서버 스펙 내에서 자체 설치 및 구동이 가능해야 함.
* **CPU:** i7-13700K
* **RAM:** 32GB
* **GPU:** RTX 4090
* **스토리지 (컨테이너):** 25GB
* **스토리지 (서버 내 홈 디렉토리):** 5GB
* *참고: 자체 구동이 물리적으로 불가능할 경우 API를 활용하는 방안도 차선책으로 고려.*



## 2. 후보군 분석

### A. 탈락 (단백질 전용 모델)

* **검토 모델:** ESMFold, OmegaFold, Local-ColabFold, AlphaFold2
* **사유:** 단백질 구조만 예측 가능하여 단백질-핵산 복합체 시뮬레이션이 필요한 본 프로젝트의 요구사항에 부합하지 않음.

### B. 설치 불가 (API 사용 시 가능)

* **검토 모델:** HelixFold 3, RFAA (RoseTTAFold All-Atom)
* **사유 및 한계:** * 다중 서열 정렬(MSA) 기반 모델이므로 온전한 설치를 위해 TB(테라바이트) 단위의 스토리지가 요구됨.
* MSA 연산을 외부로 분리하더라도 최소 2TB 이상의 스토리지와 64GB 이상의 메모리가 필요하여 현재 서버 제원을 초과함.


* **API 활용 시 리스크 (최후의 수단):**
* 대기열, 호출 횟수 제한, 네트워크 지연 등으로 인한 파이프라인 병목 현상 발생 우려.
* 수만 개의 대규모 서열 시뮬레이션을 요청할 경우 비정상적 트래픽으로 간주되어 차단될 위험성이 존재함.



### C. 설치 및 구동 가능 (최종 선정)

* **최종 선정 모델:** Chai-1
* **사유 및 가용성 분석:**
* 현재 제공된 제원의 서버 내에서 무리 없이 자체 설치 및 구동이 가능함.
* **스토리지 여유 공간 계산:** * 1회 시뮬레이션 시 생성되는 3D PDB 파일 크기는 약 2MB ~ 5MB로 예상됨.
* 전체 25GB 컨테이너 용량 중 Chai-1 설치 및 기본 OS 환경 구성 용량을 제외하면 약 10GB ~ 12GB의 여유 공간 확보 가능.
* 해당 여유 공간을 바탕으로 5MB 크기의 PDB 파일을 최소 2,000개에서 2,400개 이상 넉넉하게 저장할 수 있으므로, 대량의 데이터 처리 파이프라인을 구축하는 데 적합함.

---


# 3D 결합 에너지 파싱을 위한 외부 분석 툴 리서치

생성된 3D 구조(PDB/mmCIF) 데이터로부터 단백질-DNA 간의 물리적 결합력($\Delta G$ 등)을 추출하여 1D 딥러닝 모델의 피처(Feature)로 제공하기 위한 외부 툴 후보군을 분석했습니다.

## 1. 외부 분석 툴 후보군

### 1) PRODIGY-DNA (Protein Binding Energy Prediction)

단백질-DNA 복합체의 결합 친화도($\Delta G$)를 가장 빠르고 직관적으로 계산할 수 있는 툴입니다.

* **특징:** 복합체 인터페이스의 원자 간 접촉 면적과 잔기(Residue) 정보를 바탕으로 결합 에너지를 예측합니다.
* **장점:** 계산 속도가 매우 빠르고 CLI(Command Line Interface)를 지원하여, Chai-1의 결과물을 대량으로 처리하는 자동화 파이프라인 구축에 최적입니다.
* **활용:** 추출된 $\Delta G$ 값을 1D 모델의 추가 피처(Feature)로 직접 입력할 수 있습니다.

### 2) FoldX

단백질과 핵산 간의 물리적 상호작용을 정교한 에너지 함수로 계산하는 도구입니다.

* **특징:** 수소 결합, 반데르발스 힘, 정전기적 상호작용 등 세부적인 물리적 에너지 항목을 나누어 제공합니다.
* **장점:** 단순한 총점뿐만 아니라, 특정 위치에서의 에너지 변화를 분석할 수 있어 '결합력 점수' 파싱 모듈 설계에 유리합니다.
* **활용:** `PositionScan` 기능을 통해 특정 염기 서열 변화가 전체 결합력에 미치는 영향을 수치화할 수 있습니다.

### 3) AmberTools (MM-PBSA/GBSA)

생물물리학 연구에서 '골드 스탠다드'로 통하는 정밀 에너지 계산 툴셋입니다.

* **특징:** 분자 역학(MD) 시뮬레이션 데이터를 기반으로 자유 에너지(Free Energy)를 계산합니다.
* **장점:** 가장 물리적으로 정확한 데이터를 얻을 수 있어, 1D 모델의 예측 성능을 비약적으로 높이는 타당성 검토 자료로 활용하기 좋습니다.
* **비고:** 계산 부하가 높으므로, 제안서의 '서버 인프라 한계 검증' 단계에서 구동 범위를 설정해야 합니다.

### 4) Rosetta (InterfaceAnalyzer)

구조 생물학 분야에서 널리 쓰이는 종합 설계 툴입니다.

* **특징:** `InterfaceAnalyzer` 프로토콜을 통해 단백질-DNA 사이의 결합 면적(SASA), 수소 결합 수, 결합 에너지(dG_separated) 등을 산출합니다.
* **장점:** 매우 상세한 리포트를 제공하며, mmCIF나 PDB 파일을 파싱하여 기계학습 입력값으로 가공하기에 용이한 데이터 구조를 가지고 있습니다.

---

## 2. 설치 제원에 따른 현실적 검토 및 최종 선정

현재 서버 인프라(잔여 스토리지 약 4~5GB) 상황을 고려하여 경량화된 툴의 채택이 필수적입니다.

### A. 스토리지 용량 문제에 따른 필터링

* **채택 검토 (PRODIGY & FoldX):** 실행 파일과 구동에 필요한 라이브러리를 모두 합쳐도 수십 MB 안팎으로 매우 가볍습니다. 현재 남은 서버 공간에 설치하고 구동하는 데 전혀 무리가 없습니다.
* **배제 (AmberTools & Rosetta):** 툴 설치에만 수 GB에서 10GB 이상의 막대한 공간이 필요합니다. 현재 서버 환경에서는 물리적으로 설치가 불가능하므로 파이프라인 도입 대상에서 제외합니다.

### B. PRODIGY-DNA (최종 채택)

현재 자동화 파이프라인 아키텍처에 가장 최적화된 도구로 판단되어 최종 채택합니다.

* **직관적인 1차원 스칼라 피처:** 복합체 구조를 분석하여 자유 에너지 변화량($\Delta G$)과 해리 상수($K_d$)라는 명확한 스칼라 값을 즉시 반환합니다. 이를 기존 1D 서열 데이터 배열 끝에 결합(Concatenation)하기 매우 수월합니다.
* **배치(Batch) 처리 속도:** 연산 속도가 단일 복합체당 몇 초 이내로 빠릅니다. 수백~수천 개의 데이터를 반복문으로 처리해야 하는 자동화 스크립트의 병목 현상을 최소화합니다.
* **서버 리소스 최적화:** 극히 적은 용량을 차지하며 가볍게 동작하므로, 3D 구조 데이터를 '실시간 분석 후 즉각 삭제'하는 스토리지 관리 로직과 결합하기에 완벽합니다.

### C. FoldX (대안적 채택 보류)

훌륭한 툴이나, $\Delta G$ 단일 수치만으로 딥러닝 모델의 예측 성능이 기대치에 미치지 못할 경우에 한하여 대안적으로 검토합니다.

* **장점 (다차원 피처 제공):** 에너지를 단일 값이 아닌 수소 결합, 반데르발스 힘 등 세부 항목으로 쪼개어 수치화합니다. 이를 통해 1D 예측 모델에 '에너지 벡터' 형태의 풍부한 3D 컨텍스트를 제공할 수 있습니다.
* **치명적인 병목 현상 한계:** FoldX로 정확한 결합 에너지를 얻으려면, 계산 전 분자 구조의 물리적 충돌을 해소하는 `RepairPDB`라는 전처리 과정을 반드시 거쳐야 합니다. 단백질 크기에 따라 이 과정이 십수 분 이상 소요될 수 있어, 대량의 시뮬레이션 결과를 실시간으로 파싱하는 현재 시스템에서는 심각한 속도 저하를 유발합니다.

---

# DNABERT-2 언어 모델의 가중치를 활용한 전이학습



## 1. 핵심 원리



* 언어 모델은 이미 수십억 개의 실제 유전체 데이터를 학습하여 DNA의 진화적 보존성 및 열역학적 문맥을 스스로 학습해 둔 상태입니다.


* 이는 서열의 풀림이나 꼬여있는 정도 같은 생물학적 메커니즘도 내재되어 있다는 의미입니다.


* 입력 서열을 DNABERT 모델에 통과시켜 서열 분석을 통해 생성된 고차원 숫자 벡터를 모델에 입력값으로 제공합니다.


* 이 방식은 기존의 One-Hot Encoding 방식을 대체하게 됩니다.



## 2. DNA에 국한된 모델임에도 유의미한 효과가 있을까?



* 본 프로젝트의 모델은 DNA, RNA, 단백질이 복합적으로 작용하는 절단 과정에 대한 효율을 예측하는 모델입니다.


* 하지만 실제 모델 작동 과정에서 단백질과 RNA Scaffold는 상수(constant)이고, DNA 서열이 결정적인 실험의 차이를 만드는 변수(variant)로 작용합니다.


* 따라서 DNA의 미세한 문맥과 물리적 특성을 추출하는 모델을 전이학습하는 것으로 모델의 성능 향상에 유의미한 효과가 있을 것으로 기대됩니다.


* 뿐만 아니라 단백질과 상호작용하는 DNA의 생물학적 메커니즘도 내재되어 있기 때문에 DNA의 풀림 난이도에 관한 피처 추출도 가능합니다.


* RNA와 DNA의 상호작용도 중요하므로, ViennaRNA 패키지를 활용하여 타겟 DNA와 가이드 RNA의 결합 에너지 데이터도 결합(Concatenate)하는 방식을 활용할 예정입니다.



## 3. 적용 방법론



### A. 피처 추출기(Feature Extractor)로 사용



* **개요:** DNABERT를 번역기로만 사용하는 방식입니다.


* **과정:**
* 데이터셋의 서열들을 DNABERT에 통과시켜 임베딩 벡터로 변환합니다.


* 변환된 임베딩 벡터를 입력으로 받고 절단 효율을 출력하는 DNN 모델을 새로 설계하여 학습시킵니다.




* **아키텍처 변화 및 이점:**
* 기존에는 단순 서열 입력만으로 패턴을 찾아야 하기 때문에 CNN을 사용하였지만, 이미 DNABERT가 서열에 대한 패턴을 찾아서 제공하기 때문에 CNN이 필요 없습니다.


* 마찬가지로 단순 서열 입력은 앞뒤 순서가 의미를 가지므로 RNN을 활용하였지만, DNABERT의 출력값은 추상적인 생물학적 개념들이 압축된 실수값이기 때문에 순서가 의미를 가지지 않습니다.


* 이렇게 가벼워진 DNN 구조는 과적합을 방지하는 효과도 제공합니다.





### B. 엔드투엔드 파인튜닝(End-to-End Fine-tuning)



* **개요:** 언어 모델 자체를 개조하는 방식입니다.


* **특징:** 성능이 고점을 찍을 확률이 더 높으나, 고사양 시스템 인프라가 요구됩니다.


* **과정:**
* DNABERT 모델 구조와 가중치를 다운로드합니다.


* 기존 언어 모델의 출력층을 제거하고 절단 효율 점수를 출력하는 레이어를 연결합니다.


* 서열과 정답을 넣고 학습을 실행합니다.

---

# SaCas9 원시 데이터 분석 및 전처리 타당성 검토

## 1. 데이터 정제 개요

원시 데이터 파일(`Supplementary Table 1 Saureus model input.csv`)의 내부 구조를 상세히 분석한 결과, 과거의 결정은 데이터 공학과 도메인 지식 관점에서 매우 탁월하고 필수적인 조치였습니다. 전체 7,465개의 데이터가 3,610개(약 3,600개)로 줄어든 것은 데이터가 유실된 것이 아니라, 모델의 예측 목표를 훼손하는 '노이즈 데이터'를 완벽하게 걷어낸 결과입니다. 

## 2. 데이터 필터링의 논리적 근거 (아키텍트 관점)

원본 데이터의 `label` 컬럼 구성을 확인해 보면 그 명확한 이유를 알 수 있습니다. 

* A375 PLX: 2,083개 


* A375 viability: 1,805개 


* MOLM13 viability: 1,805개 


* 293T viability: 1,535개 


* 293T 6TG: 164개 


* A375 6TG: 73개 



위 구성을 바탕으로 특정 viability 데이터만 남겨야 했던 세 가지 이유는 다음과 같습니다. 

### 1) 치명적인 교란 변수(Confounding Variable) 제거: 약물 처리 데이터

* PLX(PLX4032, 흑색종 치료제)나 6TG(6-Thioguanine, 항암제)가 붙은 데이터들은 특정 약물이 투여된 환경에서의 세포 생존율입니다. 


* 설계하는 모델의 목표는 "순수하게 SaCas9이 DNA 서열을 얼마나 잘 자르는가"를 예측하는 것입니다. 


* 만약 약물이 투여된 데이터를 섞어버리면, 서열이 잘 잘려서 세포가 죽은 것인지 아니면 약물 때문에 죽은 것인지 모델이 분간할 수 없게 됩니다. 심지어 특정 유전자가 잘리면 오히려 약물에 내성이 생겨 세포가 살아남는 현상도 발생합니다. 


* 따라서 순수한 절단 효율을 학습하기 위해서는 약물 처리 데이터를 반드시 배제해야 합니다. 



### 2) 모델 학습을 위한 완벽한 대칭성 확보 (1805 vs 1805)

* A375 viability`와 `MOLM13 viability`는 정확히 1,805개씩 쌍(Pair)을 이루고 있습니다. 


* 이는 실험 설계자가 동일한 가이드 RNA(gRNA) 세트를 A375(흑색종)와 MOLM13(급성 골수성 백혈병)이라는 두 개의 서로 다른 암 세포주에 동일하게 적용하여 순수 생존율을 테스트했음을 의미합니다. 


* 모델 입장에서는 특정 세포주의 특성에 편향되지 않고, 두 환경에서 공통으로 나타나는 보편적인 DNA 절단 패턴을 학습할 수 있는 가장 이상적인 균형 데이터(Balanced Data)입니다. 



### 3) 293T 데이터의 불완전성 (1535)

* 동일한 순수 생존율 실험임에도 `293T viability` 데이터는 1,535개로, 다른 두 세포주(1,805개)에 비해 데이터의 개수가 부족합니다. 


* 이는 일부 가이드 RNA 실험이 누락되었거나 필터링된 상태입니다. 이 불완전한 데이터를 파이프라인에 포함시키면, 계층적 분할(Stratified Split)을 수행할 때 비율이 어긋나 모델의 안정성을 떨어뜨릴 위험이 있습니다. 

# Rosetta
## 단백질, RNA, DNA 등 생체 고분자의 3차원 구조를 예측하고 설계하기 위해 개발된 전 세계에서 가장 강력한 물리화학적 모델링 소프트웨어 제품
## 핵심 원리: 에너지 함수 (Scoring Function)
* AlphaFold 같은 AI가 진화적 패턴과 통계로 구조의 '모양'을 그려낸다면, Rosetta는 그 모양이 물리학적으로 자연계에 존재할 수 있는지(열역학적 안정성)를 검증함
   * 입체 척력 (Steric Repulsion, fa_rep): 두 원자가 물리적 한계치보다 가까워질 때 발생하는 강한 밀어냄 현상을 계산합니다.레나드-존스 포텐셜(Lennard-Jones potential) 방정식 $V(r) = 4\epsilon \left[ \left(\frac{\sigma}{r}\right)^{12} - \left(\frac{\sigma}{r}\right)^6 \right]$ 에 기반하여, 억지 결합으로 인해 원자 간 거리가 조금만 좁혀져도 척력이 기하급수적으로 치솟게 됩니다.
   * 정전기력 및 수소결합 (fa_elec, hbond): 아미노산이나 핵산 염기(Base) 사이의 전하적 끌어당김과 생명 유지의 핵심인 수소결합 네트워크를 정량화합니다.
   * 용매화 에너지 (Solvation Energy): 단백질이 물속에 있을 때 겪는 물 분자와의 상호작용을 계산하여, 소수성(물을 싫어하는) 부위가 구조 내부로 잘 숨어 안정을 찾았는지 평가합니다.
## 주요 기능 모듈
* Rosetta 내부에는 단순히 점수를 매기는 것(Scoring) 외에도 단백질 구조를 조작하는 수백 개의 모듈이 존재합니다.
   * Relaxation (구조 안정화): AI가 거칠게 빚어낸 구조를 물리 법칙에 맞게 미세 조정(Minimization)하여 억지스러운 원자 충돌을 풀어주고, 전체 자유 에너지($\Delta G$)가 가장 낮은 안정적인 상태로 유도합니다.
   * Docking (결합 예측): 떨어져 있는 두 개의 단백질이나 DNA가 물리학적으로 가장 자연스럽게 맞물리는 표면 굴곡과 각도를 찾아냅니다.
   * Design (단백질 설계): 특정 3D 구조나 기능을 가지도록 아미노산 서열을 역으로 설계합니다. 자연계에 없는 새로운 효소나 치료용 항체를 만들 때 주로 사용됩니다.
## PRODIGY-DNA와의 차이
* PRODIGY-DNA는 기본적으로 '거리 기반의 접촉 카운팅(Contact-based counting)' 모델로 단백질과 DNA 계면(Interface)에서 원자들이 특정 거리(보통 5.5Å) 이내에 몇 개나 존재하는지 그 '개수'를 세어 결합 친화도($\Delta G$)를 추정함
   * 시뮬레이션 모델이 돌연변이 서열을 억지로 결합된 모양으로 출력하면 원자들이 어쨌든 가까이 붙어있게 되므로 PRODIGY-DNA는 결합력이 강하다고 판단함
* 반면, Rosetta와 FoldX는 '원자 단위의 물리학적 힘장(Full-atom Force Field)'을 사용함
* Lennard-Jones 척력 방정식
   * 서열이 바뀌어 크기나 모양이 다른 염기(Base)가 기존 자리에 억지로 구겨 넣어지면, 원자들끼리 서로 영역을 침범하는 입체 장애(Steric Clash)가 발생하게 됨
   * Rosetta는 원자의 전자구름이 비정상적으로 겹쳤다고 판단하여, 단 0.1~0.5Å만 겹쳐도 척력 점수(fa_rep)를 기하급수적(거리의 12제곱에 반비례)으로 높게 출력함