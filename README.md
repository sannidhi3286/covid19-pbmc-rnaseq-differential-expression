# COVID-19 Blood RNA-seq: Differential Gene Expression (Python + PyDESeq2)

## Question
Which genes are more or less active in the blood immune cells (PBMCs) of COVID-19 patients than in healthy people?

## Data
- Dataset: GEO GSE152418 (Arunachalam et al., Science 2020). Human PBMC RNA-seq, Illumina NovaSeq 6000.
- Counts file: `GSE152418_p20047_Study1_RawCounts.txt.gz`. Download it from the GEO page (Supplementary files). It is not stored in this repo.
- Samples used: 14 COVID-19 patients and 17 healthy controls (31 samples).
- Removed: 1 convalescent (recovered) sample and 2 repeat blood draws from the same patients (first draw kept).
- `sample_metadata.csv`: group, severity, patient ID and keep/drop decision for each sample.

## Tools
Python, pandas, scikit-learn, matplotlib, PyDESeq2, Google Colab

## Method 
1. Load raw counts and the sample table.
2. Remove genes with fewer than 10 total reads (60,683 to about 35,410 genes).
3. Fit the differential expression model (PyDESeq2).
4. PCA to check the groups separate.
5. Volcano plot and top genes.
6. Interpret the top genes.

## Results
- 31 samples (14 COVID-19, 17 healthy); 35,410 genes tested after filtering.
- PCA: COVID-19 and healthy samples separate along PC1 (17.4% of variance). PC2 explains 8.5%. COVID-19 samples vary more than healthy ones.
- Differential expression (PyDESeq2, padj < 0.05 and |log2 fold change| > 1): 3,394 significant genes, 3,064 higher and 330 lower in COVID-19.
- Top up genes: 9 of 10 are cell-division genes (TK1, PLK1, RRM2, CCNA2, AURKB, UBE2C, TPX2, FOXM1, BIRC5). The 10th is IGHV4-59, an antibody gene. One possible reading is more dividing antibody-producing cells in COVID-19 blood. This is a hypothesis; bulk RNA-seq cannot separate cell types.
- Top down genes show no clear theme.

![PCA](pca.png)
![Volcano plot](volcano.png)

Result tables: all_results.csv, all_results_with_symbols.csv (with gene names), top10_up.csv, top10_down.csv.

## Limits
- Small sample size (14 vs 17).
- The sample table has no age information, so age matching could not be checked.
- One cohort (one site, Atlanta), blood cells only, no lab follow-up.
- Bulk blood RNA-seq: differences can reflect changes in cell mix, not only gene activity.
- COVID-19 samples mix severity (4 moderate, 8 severe, 2 ICU).
- Repeat blood draws from the same patient: first draw kept.
- Software: Python, pydeseq2 0.5.4, pandas 2.2.3. Thresholds (adjusted p < 0.05, |log2 fold change| > 1) were chosen by me, not tuned.## Results
- 31 samples (14 COVID-19, 17 healthy); 35,410 genes tested after filtering.
- PCA: COVID-19 and healthy samples separate along PC1 (17.4% of variance). PC2 explains 8.5%. COVID-19 samples vary more than healthy ones.
- Differential expression (PyDESeq2, padj < 0.05 and |log2 fold change| > 1): 3,394 significant genes, 3,064 higher and 330 lower in COVID-19.
- Top up genes: 9 of 10 are cell-division genes (TK1, PLK1, RRM2, CCNA2, AURKB, UBE2C, TPX2, FOXM1, BIRC5). The 10th is IGHV4-59, an antibody gene. One possible reading is more dividing antibody-producing cells in COVID-19 blood. This is a hypothesis; bulk RNA-seq cannot separate cell types.
- Top down genes show no clear theme.

![PCA](pca.png)
![Volcano plot](volcano.png)

Result tables: all_results.csv, top10_up.csv, top10_down.csv.

## Limits
- Small sample size (14 vs 17).
- The sample table has no age information, so age matching could not be checked.
- One cohort (one site, Atlanta), blood cells only, no lab follow-up.
- Bulk blood RNA-seq: differences can reflect changes in cell mix, not only gene activity.
- COVID-19 samples mix severity (4 moderate, 8 severe, 2 ICU).
- Repeat blood draws from the same patient: first draw kept.
- Software: Python, pydeseq2 0.5.4, pandas 2.2.3. Thresholds (adjusted p < 0.05, |log2 fold change| > 1) were chosen by me, not tuned.
