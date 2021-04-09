A metagenomic analysis consists of various steps. Below you will find all of the steps you will need to do to get a MAG (Metagenome Assembled Genome) of good quality. You will be starting with the first analysis. Once you will get your bin, you will continue with the Bin targeted reassembly.     
     
1. Quality check using [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
2. Quality trimming and adapter trimming using [BBDuk](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/)
3. Quality check using FastQC
4. Optional: Deduplication using [Clumpify](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/clumpify-guide/)
5. Optional: Quality check using FastQC
6. Assembly using [Megahit](https://github.com/voutcn/megahit)
7. Readmapping using [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml#mapping-quality-higher-more-unique)
8. Binning using [CONCOCT](https://github.com/BinPro/CONCOCT) and [Metabat2](https://bitbucket.org/berkeleylab/metabat/src/master/)
9. Bin refinement using the Bin_refinement module of [Metawrap](https://github.com/bxlab/metaWRAP)
10. Classification of your Bins by using [GTDB_tk](https://github.com/Ecogenomics/GTDBTk)
11. Bin statistics using [CheckM](https://ecogenomics.github.io/CheckM/)
12. Choose your Bin(s)
13. Extract 16S rRNA genes from your Bin(s) using [RNAmmer](http://www.cbs.dtu.dk/services/RNAmmer/)

<p align="center">
<img src="https://github.com/mmaeke/Labrotation_Metagenomics/blob/main/Pictures/Metagenomics.png" />
</p>



## Bin targeted reassembly
14. Remapping clean reads onto the extracted Bin(s)
15. Extract new forward and reverse reads from your mapped files
16. Reassembly using [SPAdes](https://github.com/ablab/spades)
17. New Binning usind Metabat2 / CONCOCT
18. Remapping clean reads onto the Bin(s)
19. Extract new forward and reverse reads from your mapped files
...
20. Annotation using [Prokka](https://github.com/tseemann/prokka) and [Rast_tk](https://rast.nmpdr.org/)

<p align="center">
<img src="https://github.com/mmaeke/Labrotation_Metagenomics/blob/main/Pictures/Reassembly.png" />
</p>






