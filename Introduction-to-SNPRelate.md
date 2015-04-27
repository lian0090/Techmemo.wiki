SNPRelate Tutorial
http://corearray.sourceforge.net/tutorials/SNPRelate/

* read in data from plink bed file
```R
    bed <- "dupe_removed.bed"
    fam <- "dupe_removed.fam"
    bim <- "dupe_removed.bim"

    snpgdsBED2GDS(bed, fam, bim, "SNP_ALL.gds")
    genofile <- snpgdsOpen("SNP_ALL.gds")
```
* Get Attributes 
```R      
     genofile <- snpgdsOpen("SNP_ALL.gds")
# Get the attributes of chromosome coding
     get.attr.gdsn(index.gdsn(genofile, "snp.chromosome")) 
     ids=snpgdsSummary("SNP_ALL.gds")
     #p is the Number of biallelic unique SNPs (SNPs on sex chromosomes are not included) 
     p=length(ids$snp.id)
     N=length(ids$sample.id)
# Get all the SNP ID
snp.id=read.gdsn(index.gdsn(genofile, "snp.id"))
```
* Get genotypes
```R
#get SNPs for all individuals and 100 SNP ids.
#SNP in columns (snpfirstdim=F)
geno=snpgdsGetGeno(genofile,sample.id=NULL,snp.id=ids$snp.id[1:100],snpfirstdim=F)
dim(geno)
[1] 2994  100
#get the first 30 SNPs for all individuals
geno <- read.gdsn(index.gdsn(genofile, "genotype"), start=c(1,1), count=c(-1,30))
dim(geno)
[1] 2994   30
```