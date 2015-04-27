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
```
