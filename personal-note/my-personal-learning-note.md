## Bioinformatics

This file is inspired by 
Let's be ready for the interview ;)

#### Gene Expression
 
Gene expression describes how active a gene is. One way to estimate this is by measuring the amount of RNA produced from that gene.

For example, the same gene may be more active in cancerous tissue than in healthy tissue.

> Why do cells with the same DNA have different functions?

different cells express different sets of genes, allowing them to produce different proteins and perform different role.

#### DNA vs. RNA

DNA stores genetic information, whereas RNA helps cells use that information.

| Feature | DNA | RNA |
| --- | --- | --- |
| full name | Deoxyribounucleic Acid | Ribounucleic Acid |
| Strcutre | usually double-stranded | usually single stranded |
| Bases | ATCG | AUCG|
| Stability | more stable | less stable generally |
| Function | stores genetic information | Helps express and regulate genetic information |

- **Transcription**: DNA information is copied into RNA.
- **Translation**: Messenger RNA is used to produce proteins.

> DNA tells us what genetic information a cell contains, whereas RNA helps us understand which genes are being expressed. By analyzing RNA, we can identify differences in gene activity between cancerous and healthy tissues.

#### RNA Sequencing (RNA-seq)

RNA-seq is a technique used to identify and measure RNA molecules in a biological sample. It helps researchers understand which genes are active and how strongly they are expressed.


## Machine Learning

#### Data Leakage

data leakage happens when information that should be unavailable during training influences the model. For example, if samples from the same patient appear in both training and test sets, the model may learn patient-specific patterns.

> How to prevent data leakage in biomedical research?

By spliting the data by paatient and perform preprocessing and feature selection using only training data.

#### Overfitting

it occurs when a model learns training patterns and noise, reducing its ability to generalise to unseen data.


| Traning accuracy | Test accuracy |
| --- | --- |
| 99% | 65% |
| 91% | 89% |

the first model suffers from overfitting.

> Why is overfitting common in bioinformatics?

> Gene-expression datasets often contain thousands of features but relatively few patients. hig-dimensional, small sample size (p >> n)

How to reduce overfitting?

- feature selection
- regularisation
- simpler models
- more training data
- cross-validation for model-selection
