A metagenomic analysis consists of various steps. Below you will find all of the steps you will need to do to get a MAG (Metagenome Assembled Genome) of good quality. You will be starting with the first analysis. Once you will get your bin, you will continue with the Bin targeted reassembly.     
     
1. Quality check using FastQC
2. Quality trimming and adapter trimming using BBDuk
3. Quality check using FastQC
4. Optional: Deduplication using Clumpify
5. Optional: Quality check using FastQC
6. Assembly using Megahit
7. Readmapping using BBMap
8. Binning using CONCOCT and Metabat2
9. Bin refinement using the Bin_refinement module of Metawrap
10. Classification of your Bins by using GTDB_tk
11. Bin statistics using CheckM
12. Choose your Bin(s)
13. Extract 16S rRNA genes from your Bin(s)

<p align="center">
<img src="https://github.com/mmaeke/Labrotation_Metagenomics/blob/main/Pictures/Metagenomics.png" />
</p>



## Bin targeted reassembly
14. Remapping clean reads onto the extracted Bin(s)
15. Extract new forward and reverse reads from your mapped files
16. Reassembly using SPAdes
17. New Binning usind Metabat2 / CONCOCT
18. Remapping clean reads onto the Bin(s)
19. Extract new forward and reverse reads from your mapped files
...
20. Annotation using Prokka and Rast_tk

<p align="center">
<img src="https://github.com/mmaeke/Labrotation_Metagenomics/blob/main/Pictures/Reassembly.png" />
</p>






