You will be working with different programs to analyze your metagenome. Depending on which server you work, you might need to install some programs yourself.

This is a list of all the programs we will be using:     

**FastQC**   Quality check   
**BBDuk**   Adapter trimming, quality trimming and deduplication   
**Kraken2/Bracken**   Optional: abundance estimation   
**Megahit**   Assembly   
**Bowtie, BBMap**   Readmapping   
**Samtools**   Converting your files from .sam to .bam and .bam.bai  
**Anvio**    Analysis and visualization platform for microbial 'omics     
**Metabat2, CONCOCT**   Binning   
**Metawrap bin_refinement**   Bin_refinement   
**GTDB_tk**   Bin classification    
**CheckM**   Bin statistics   
**SPAdes**   Reassembly   
**Prokka**   Annotation   
**RNAmmer**   Finding 16S genes

The easiest way to install most of these programs is via Anaconda.Anaconda is a data science platform, via which you can download most bioninformatic programs.

You can easily download anaconda by typing
```
mkdir Downloads
cd Downloads
wget https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh
```
in the command line. This sould then download the most recent anacodna version.
To then install anaconda you need to run:
```
cd Downloads
bash Anaconda3-2020.11-Linux-x86_64.sh
```
You then probably need to type "yes" or Enter a few times into the command line.
Further you need to initialize Anaconda after installation by typing:
```
source PATH/TO/CONDA/bin/activate 
conda init
source ~/.bashrc
conda config --set auto_activate_base False
```
Further, you need to install some anaconda channels:
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
You now should be able to install all programs you will need for your metagenomic analysis.
When working with anaconda you can create new environments. These environments can have different python versions. These different python versions are needed for different programs. Some use the latest versions, others need some previous versions to be run. You always should check in advance which Python version a program requires. You then might need to create different conda environments for those different programs.

We will be working with one program of the Metawrap Pipeline. Many of the other programs you will be using are already included in that environment, so you might start with installing that environment. Further, you can then install all other programs you will need, some might need a new environment. You will find more in the installation instructions of the single programs.

On the [Conda Cheat Sheet](https://github.com/mmaeke/Labrotation_Metagenomics/blob/main/conda-cheatsheet.pdf) you can find some commands which will help you in your program installation.
