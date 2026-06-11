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

### 1. AsCpf1 (Cas12a) crRNA Direct Repeat 서열

* **논문:** Deep learning improves prediction of CRISPR–Cpf1 guide RNA activity (Kim et al., 2018)
* **링크:** [https://www.nature.com/articles/nbt.4061](https://www.nature.com/articles/nbt.4061)
* **서열:** `UAAUUUCUACUAAGUGUAGAU` (21nt)
* **특징:** Cpf1(Cas12a)은 Cas9과 달리 tracrRNA가 필요하지 않으며, 타겟을 인식하는 스페이서(Spacer) 서열 앞(5' 방향)에 위와 같은 짧은 Direct Repeat(DR) 서열이 스캐폴드 역할을 하여 결합합니다.

### 2. SpCas9 variants sgRNA 스캐폴드 서열

* **논문:** Prediction of the sequence-specific cleavage activity of Cas9 variants (Kim et al., 2020)
* **링크:** [https://www.nature.com/articles/s41587-020-0537-9](https://www.nature.com/articles/s41587-020-0537-9)
* **서열:** `GUUUUAGAGCUAGAAAUAGCAAGUUAAAAUAAGGCUAGUCCGUUAUCAACUUGAAAAAGUGGCACCGAGUCGGUGCUUUU`
* **특징:** 13종의 SpCas9 변이체 스크리닝을 위해 보편적으로 사용되는 표준 SpCas9 sgRNA 스캐폴드입니다. 타겟을 인식하는 20bp 스페이서 서열 뒤(3' 방향)에 결합합니다.

### 3. SaCas9 sgRNA 스캐폴드 서열

* **논문:** Orthologous CRISPR–Cas9 enzymes for combinatorial genetic screens (Najm et al., 2018)
* **링크:** [https://www.nature.com/articles/nbt.4048](https://www.nature.com/articles/nbt.4048)
* **서열:** `GUUUUAGUACUCUGUAAUGAAAAUUACAGAAUCUACUAAAACAAGGCAAAAUGCCGUGUUUAUCUCGUCAACUUGUUGGCGAGAUUUUU`
* **특징:** 포도상구균(Staphylococcus aureus) 유래 Cas9에 특화된 스캐폴드 서열로, SpCas9과 직교성(Orthogonality)을 가져 서로 간섭하지 않습니다. 마찬가지로 타겟 스페이서 서열 뒤(3' 방향)에 결합합니다.
•	특징: 포도상구균(Staphylococcus aureus) 유래 Cas9에 특화된 스캐폴드 서열로, SpCas9과 직교성(Orthogonality)을 가져 서로 간섭하지 않습니다. 마찬가지로 타겟 스페이서 서열 **뒤(3' 방향)**에 결합합니다.

---