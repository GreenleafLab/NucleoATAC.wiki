The nucleoatac command line function contains several subcommands used for calling nucleosomes.  The "run" subcommand is a wrapper for the other three using standard options-- for more flexibility, run "occ" then "vprocess" then "nuc". For each subcommand, options can be viewed as `nucleoatac subcommand --help`.

Prior to using nucleoatac to call nucleosomes, you will need at least three types of files:

1) Bam file with aligned reads.  These generally will be filtered for reads not mapping to mitochondria & reads with high mapping quality.

2) Fasta file with genome used in alignment.  This file must be indexed (using [samtools](http://samtools.sourceforge.net/samtools.shtml#2) faidx)

3) Sorted bed file with regions for which nucleosome analysis is to be performed.  These regions will generally be broad open-chromatin regions (i.e. regions called by MACS2 with the --broad flag).  It is potentially advisable to extend these regions a bit (e.g. using bedtools slop).  Regions should not overlap so it is advisable to use bedtools merge on these regions.

For calling nucleosomes with mostly default parameters, use
```
nucleoatac run --bed <bedfile> --bam <bamfile> --fasta <fastafile> --out <output_basename>
```


