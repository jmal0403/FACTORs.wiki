
# Introduction:

The functional eigenvector (FEV) is the discrete probability mass function of calculated functional association statistics (FAS) for each member (gene, transcript, or protein) of a result set. FEVs act as flexible containers and filters for comparing reference gene expression profiles (RGEPs) derived from functional association summary statistics (text.file) or high-dimensional single-cell RNA sequencing data (scRNA) within and across experiments.

FEVs were born out of necessity. In working with many hundreds of genes and thousands of annotation results, we needed a precise and standardized method for directly comparing and testing functional association statistics at the molecular level. Thus, we developed the FEV as the container and filter for functional hypothesis testing using direct and congruent functional association statistics (FAS). We propose functional eigenvectors as a new and improved paradigm for increasing biological relevance and precision in defining function in an area where multiple hypothesis testing is largely uncontrolled.

# Overview:

### Our novel framework consists of four main components: 

### - Quality control (sample- and transcriptome-wide)
### - Automated variable or gene marker selection
### - Functional eigenvector construction
### - Functional cross-correlation function (CCF) hypothesis testing

## Description

Functional eigenvectors can be constructed from any gene, transcript, or protein list with supplied functional association, rank, or weighting scores. SinglE-Cell deRived EigenTraits or SECRETs are constructed from high-dimensional scRNA counts using differential expression, linear regression, or machine learning algorithms and can be defined at different levels according to the phenotype under study, such as cell type, cell state, treatment or other phenotype. SECRETs provide a precise, standardized, and flexible methodology for defining and directly testing functional associations, terms, and ontologies at the molecular-level within and across experiments.   

  


