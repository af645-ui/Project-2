# Project-2
This project uses TCGA (The Cancer Genome Atlas) data to investigate whether the expression of AURKA (Aurora kinase A) changes when TP53 is mutated in breast invasive carcinoma (BRCA). The project is made up of 2 parts. First, the patient cohort is cleaned as seen in Notebook 1. Notebook 2 is then an analysis of AURKA expression across cancer types, cancerous and benign tissue, and also a comparison of TP53-mutant with wild-type tumours. To run it open each notebook in Google Colab, enter your username in the first
code cell, then restart and run all the cells. The data will download automatically.

Notebook 1: 
Converted TCGA barcodes to patient IDs theb standardised cancer-type labels and mapped sample codes to readable labels, converted the different missing-value markers
to NaN, converted follow-up from days to years, and removed duplicate samples.

Notebook 2:
An Expression landscap function that took the emedian log2TPM per cancer type for tumourous samples. The next step was a statistical analysls using the Mann-Whitney u test. Lastly to find the TP53 status, any tumour with an unknown TP53 was excluded.

Resutls:
A cohort 1,093 patients, 1,212 samples (1,099 tumour, 113 normal), a median follow-up 2.5 years, 198 deceased.
AURKA is about 14-fold higher in tumours than normal tissue (+3.83 log2, p = 6.2 × 10^-101) and AURKA is about 2.4-fold higher in TP53-mutant than wild-type tumours (+1.27 log2, p = 2.7 × 10^-32). The results fit the idea that AURKA is a proliferation gene rather than a direct p53 target.

An important point to mention is that in breast cancer the Tp53 mutants are aggressive and proliferate quickly and to a great extent. The association between the two could actually refelct the effect of a spesific tumour subtype and not the TP53 mutant. Another issue with the study was that the median follow-up is 2.5 years, limiting the potentail of analysis of long term clinical outcomes. Lastly task 4 was not completed.
