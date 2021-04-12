#### Quality check
Before starting the analysis a first quality check needs to be performed (FastQC).

To figure out which commands you need to use you have two options:
1. You can search for a manual for FastQC in the internet.
2. You open the terminal and activate the conda environment you installed FastQC in. By then typing: `fastqc --help` or `fastqc -h` in the commandline a manual will open.

To run a quality check you will need your input (Read 1 and Read 2), an output directory in which the program shall put the output, a paramter to specify your input file format (fastq) and an option to specify how much computing memory you want to use.

#### Adapter trimming
After the quality check you will have an insight into the quality of your reads. From these files you then decide how you want to trim your reads, so they will end up having better quality.

Usually the first step is to trim the adapters off your reads. You will find a file of the most common adapters in: ```anaconda3/envs/metagenomics/opt/bbmap-38.86-0/resources/adapters.fa```  
Before you can now trim the adapters you need to copy this `adapters.fa` file into your working directory (The directory from which you do your work, in this case probably your Metagenomics folder).

After copying this file to your working directory you should now be able to perform the adapter trimming, first on the right side, then on the left side (two commands). So, you need your TWO input files and TWO output files. The forward read input will hereby end in the adapter trimmed forward read output, the reverse read input ends in the adapter trimmed reverse read output. For trimming the adapters you will need a reference adapters file. Also you need a parameter specifying the side you trim, right or/and left. Then you also need a kmer size for the trimming, you also want to allow to trim shorter kmer sizes at the end of the read. Further you need to use a parameter which allows to trim adapters based on pair overlap detection and another one which specifies to trim both reads to the same length (in case only one of the reads contained an adapter and was trimmed). Last, you also need a parameter to specify the computing memory.

After running this command all adapters should be trimmed. Now we need to do a quality trimming.

#### Quality trimming
The Quality trimming can be performed on both reads at the same time. First, you need commands to specify your two input files and your two output files. Then you need a parameter specifying that you want to trim on the left and the right side of the reads. We want to quality trim the reads with a quality of 20. All reads with an average quality of 10 or less should be discarded. The minimum length of the reads, which will be kept, should be 100. Also, you might have seen that the base sequence content was quite oscillating in the beginning of the read. Therefore you want to remove the first 5-10 bases. For the end of the read you do not need a trimming of bases. Last, you also need a parameter to specify the computing memory.


#### Quality check
After doing the quality trimming you need to repeat the quality check to make sure that you removed all bad sequences.

