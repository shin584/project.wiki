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
## **SpCas9 학습 데이터의 서열 포맷 :** 4 nt left neighboring sequence + 20 nt protospacer + 3 nt PAM+ 3nt right neighboring sequence (총 30bp)


## **SpCas12a 학습 데이터의 서열 포맷 :** 4 nt left neighboring sequence + 4nt PAM + 23 nt protospacer + 3nt right neighboring sequence (총 34 bp)


## **SaCas9 학습 데이터의 서열 포맷 :** 4 nt left neighboring sequence + 21nt protospacer + 6nt PAM + 5nt right neighboring sequence (총 36bp)

