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

## Method (in progress)
1. Load raw counts and the sample table.
2. Remove genes with fewer than 10 total reads (60,683 to about 35,410 genes).
3. Fit the differential expression model (PyDESeq2).
4. PCA to check the groups separate.
5. Volcano plot and top genes.
6. Interpret the top genes.

## Results
Coming soon.

## Limits
- Small sample size (14 vs 17).
- The sample table has no age information, so age matching could not be checked.
- One cohort, blood cells only, no lab follow-up.
- Thresholds (adjusted p < 0.05, |log2 fold change| > 1) were chosen by me.
