|= **Overview of FAST ** |=Links
|This page describes in details the various input/output options and input/output files for FAST. FAST is an application for efficiently running several gene based analysis methods simultaneously and efficiently on the same data set. The following methods are implemented using both linear regression (for quantitative traits) and logistic regression (for dichotomous traits):

(1) [GWiS](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1002177)
(2) [Bimbam](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.0030114)
(3) [Vegas](http://www.sciencedirect.com/science/article/pii/S0002929710003125)
(4) [MinSNP](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1002177)
(5) [MinSNP-Gene](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1002177)
(6) [Gates](http://www.sciencedirect.com/science/article/pii/S0002929711000498)
(7) Single SNP Regression
(8) All the above methods using summary data (single snp regression coefficients and standard errors).

For ease of analysis of genome-wide data, a single chromosome can be run at a time so that all chromosomes can be run in parallel in a computer cluster. If you need to run specific chromosomal regions, see [FAQ](https://bitbucket.org/baderlab/fast/wiki/FAQ) 

FAST 2.4 is an updated beta version of FAST, which added the following functions: 

(1) Single SNP Cox proportional hazard model 
(2) Gene-based Cox proportional hazard model in GWiS framework 
(3) SNP And Pleiotropic PHenotype Organization (SAPPHO), a new tool we developed for detecting pleiotropic associations. 

For FAST 2.4, SAPPHO methods could be run in both genotype and summary mode, while Cox models could be run only in genotype mode. \\\\Contact : jianan.zhan@jhu.edu, pchanda2@jhmi.edu \\\\ Citation: Chanda P, Huang H, Arking DE, Bader JS (2013) Fast Association Tests for Genes with FAST. PLoS ONE 8(7): e68585. doi:10.1371/journal.pone.0068585 [[http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0068585 | Link]] | [[https://bitbucket.org/baderlab/fast/downloads/FAST.tar.gz|   Download FAST]] \\ \\ [[https://bitbucket.org/baderlab/fast/downloads/FAST.2.4.tar|   Download FAST.2.4]] \\ \\ [[ http://dx.plos.org/10.1371/journal.pone.0068585|FAST Paper ]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/Installation|Installation]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/Quickstart|QuickStart]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/Options%20for%20running%20FAST|Program Options]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/InputFileFormats|Input File Format]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/OutputFileFormats|Output File Format]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/IntegratedReport|Merging Results of the Methods]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/Examples|Examples]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/RefHaps|Reference haplotypes from 1000G]] \\ \\ [[https://bitbucket.org/baderlab/fast/wiki/FAQ|FAQ]]
