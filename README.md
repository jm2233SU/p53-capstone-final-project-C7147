# Does `AURKA` respond to p53 loss in stomach cancer?

Gene `AURKA`  
Cancer type `STAD` (stomach adenocarcinoma)

## The question
p53 normally stops damaged cells from dividing. I wanted to know whether `AURKA` behaves differently in stomach tumours where `TP53` is mutated.

## What I compared

| Comparison | Group A | Group B |
|---|---|---|
| Tumour vs normal | tumour (n = 414) | normal (n = 174) |
| Tumours only | `TP53` mutant (n = 200) | `TP53` wild-type (n = 210) |

I compared the medians of `log2(TPM + 0.001)` expression with a Mann-Whitney U test. I left out tumours where `TP53` status was unknown.

## What I found
`AURKA` is about 1.5 times higher in `TP53`-mutant tumours (+0.62 log2, p = 9.4 × 10⁻¹⁰). This fits with it being a proliferation gene: without p53, cells keep dividing.

## The notebooks
- `Andrea_01_cohort_table.ipynb`: cleaning the patient data and making Table 1
- `Andrea_02_p53_analysis.ipynb`: the main analysis and figure
- `03_extension.ipynb`: the same `TP53` test in 12 cancer types

## How to run it
Open a notebook in Google Colab and click **Runtime → Restart and run all**. The data downloads by itself.

The data is from TCGA, via the course repository `HocheggerLab/tcga-capstone-2026`.
