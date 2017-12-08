**Option**           | **Value**                   | **Comments**
---------------------|-----------------------------|---
--help               |       -          |  To see all the options described in this table.
--mode               |genotype/summary  |  MANDATORY option specifying the type of input data.
  ss                 |**mode = genotype**| ss.
--impute2-file       | File name         |  MANDATORY option for mode = genotype. It specifies the file containing the imputed genotype probabilities in IMPUTE2 format.
--impute2-info-file  |  File name        | MANDATORY option for mode = genotype. It specifies the file containing the SNP imputation information in IMPUTE2 format.
--tped-file          | File name         | MANDATORY option for mode = genotype. It specifies the file containing the genotype dosages for a single chromosome.
--snpinfo-file       | File name         | MANDATORY option for mode = genotype. It specifies the file containing the SNP chromosome and positional base-pair information. Must be for a single chromosome sorted in increasing order of base-pair positions.
--mlinfo-file        | File name         | MANDATORY option for mode = genotype. It specifies the file containing the SNP allele and imputation quality information. Must be for a single chromosome in same order as the snpinfo-file.
--indiv-file         | File name         | MANDATORY option for mode=genotype. This file contains the individual IDs of the samples in the same order as the individuals in the tped-file.
--trait-file         | File name         | MANDATORY file for mode=genotype containing the phenotype and optionally, the covariates.
--scale-pheno        |      -            | For mode=genotype, option to scale the phenotype to have unit variance
--quantile-pheno     |      -            | For mode=genotype, option to use normal quantile transformation to transform the phenotype to normal distribution
--num-covariates     |  value            | count of covariates, NOT for Cox models; to include covariates for Cox models, please use "--cox-cov" option (default = 0)
||*The following three options are for FAST.2.4 ONLY*
--cox-strata         |  value            | count of factors that CoxPH models are stratified on, for Cox methods only (default = 0)
--cox-cov            |  value            | count of covariates for CoxPH models, for Cox methods only (default = 0)
                     |**mode = summary** |