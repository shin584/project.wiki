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