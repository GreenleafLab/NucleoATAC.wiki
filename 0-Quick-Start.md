Installation: 

For global install of latest version:

```
git clone https://github.com/GreenleafLab/NucleoATAC.git
cd NucleoATAC
sudo pip install .
```
For more details, alternate installation schemes, or trouble-shooting, see [Installation](https://github.com/GreenleafLab/NucleoATAC/wiki/2-Installation)

Calling nucleosomes:

Prior to using nucleoatac to call nucleosomes, you will need at least three types of files:

1) Bam file with aligned reads.  These generally will be filtered for reads not mapping to mitochondria & reads with high mapping quality.

2) Fasta file with genome used in alignment.  This file must be indexed (using [samtools](http://samtools.sourceforge.net/samtools.shtml#2) faidx)

3) Sorted bed file with regions for which nucleosome analysis is to be performed.  These regions will generally be broad open-chromatin regions (i.e. regions called by MACS2 with the --broad flag).  It is potentially advisable to extend these regions a bit (e.g. using bedtools slop).  

For calling nucleosomes with mostly default parameters, use
```
nucleoatac run --bed <bedfile> --bam <bamfile> --fasta <fastafile> --out <output_basename> --cores <number_of_cores_to_use
```

See nucleoatac run --help for all options for this command.  For altering more parameters, use the nucleoatac 'occ', 'vprocess', and 'nuc' subcommands instead of 'run'.  For more details on these subcommands, see [nucleoatac](https://github.com/GreenleafLab/NucleoATAC/wiki/5-nucleoatac)
