# Kidney Cancer Gene Expression


## Question

Are gene-expression patterns associated with cancer subtype,
sequencing platform, or both?

 I explored how **CA9** expression varies by cancer subtype and sequencing platform.

## Data

[GSE312695 on GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE312695)




## 1. Were cancer subtypes evenly distributed across platforms?

No. All 18 NovaSeq samples were papillary. The 122 DNBSEQ samples included 94 clear cell and 9 papillary tumours.

## 2. How did CA9 expression compare across platforms in papillary tumours?

<div align="center">
  <img src="results/q2.png" alt="Q2">
</div>

The medians were close (0.84 on NovaSeq and 0.92 on DNBSEQ).

## 3. How did CA9 expression compare across subtypes on DNBSEQ?

<div align="center">
  <img src="results/q3.png" alt="Q3">
</div>

The median was higher in clear cell tumours (7.49) than in papillary tumours (0.92).

Both comparisons used the same nine papillary DNBSEQ samples. Expression is reported as log₂(CPM + 1).


## Conclusion

In this dataset, **CA9 gene expression showed a stronger association with cancer subtype than with sequencing platform.** However, the limited and uneven distribution of samples prevents us from ruling out platform effects or generalizing the findings to other genes.