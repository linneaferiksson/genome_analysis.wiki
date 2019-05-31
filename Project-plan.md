
The aim of this project is to characterize the genetic differences causing divergence in the development of the bat forelimb and hindlimb. This has been done in the paper I’m working with, so another aim of the project is to try to recreate some parts of the results they got by using the same methods and procedures as they used. A comparison of our result against their result will tell us how likely their theory is. 

The analyses I will perform in order to answer these questions, and the order in which i will perform them can be seen in the table below. The DNA and RNA assembly seems to be the most time consuming parts of this project. 

* Reads preprocessing: trimming + quality check (before and after): Illumina - Trimmomatic
* Genome assembly of Illumina reads: Illumina - SOAPdenovo/Spades  
* Assembly quality assessment: Illumina - FastQC
* Transcriptome assembly:  Illumina - RNA Trinity
* Structural and functional annotation: Eukaryotes - Maker2
* Differential expression analyses: Count features - Htseq
* Biological interpretation of the results: MUMmerplot

![](https://github.com/linneaferiksson/genome_analysis/blob/master/Skärmavbild%202019-05-31%20kl.%2021.21.01.png)

In the time frame for this project I’ve added deadlines for the project plan and for when the different methods should be finished. 
* 4/4 - Project planning and finish the project plan
* 12/4 - Genome assembly
* 24/4 - Transcriptome assembly
* ⅖ - Genome annotation
* 7/5 - RNA mapping


I expect that this project will generate a lot of data, which is why i will try to run and store most of my work and methods on a cloud via UPPMAX. 

The organization of my data is really important in this project, which is why i will organize it according to this:
* Metadata:  I will save my metadata, i.e. information about my data, in excel sheet. These tables will be read by computers and they need to be structured to avoid parsing errors. In my case the metadata will consist out of information about my sequencing data and how it was generated. 

* Data: My data will be saved in plain text files as .tsv, i.e. tab-separated values, or as .csv means comma-separated values. Also, the data files should be compressed, especially big data files. 

* Data and code should be separated: My code will be kept in a repository with version control through GitHub. Small data files will also be included in my repository, but big data files will never be kept in the repository. Small data files can be final results, figures and text.

* Unique and informative names: The read files I’ll be working with will be named as their SRA accessions. The raw data will have the original names. I will also use symbolic links that will create shortcuts to the original files, but they will have different names

* Folder and file naming: I will be using numbers

