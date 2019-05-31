All the methods used for this project is described here. The scripts and commands used to run them are either found on this page or in "code" folder.

In order to run the methods and scripts named here, the correct modules needs to be loaded. This can be done with this command:
`module load MODULE`

Commonly used modules for these methods are BIOINFO-TOOLS and SAMTOOLS. 
 
# Collection of data
The raw data used in this course was provided to us students. Due to the size of the bat-genome it was not possible to run the mandatory analyses in this course during the short time frame we had. Therefore a subset of the genome was provided as well, which was was the data I used. The data consisted out of these categories:

* A reference genome
* Raw RNA data
* Pretrimmed RNA data
* Pretrimmed WGS data

Since the main scientific purpose for this project was to analyze the genetic determinants in the development off the bat wing, the RNA data was collected from different development stages and limbs. The provided data was already divided into these groups:

* CS15 + Forelimb
* CS15 + Hindlimb
* CS16 + Forelimb
* CS16 + Hindlimb
* CS17 + Forelimb
* CS17 + Hindlimb

In order to use the provided data I had to create a so called softlink from my home directory to the raw data. This was done with the following command:

`ln -s /proj/g2019003/nobackup/private/Your_Project/raw_data/file ./raw_data/`

# 1. Preprocessing
## Quality Assessment
FastQC (Andres S., 2010) was used to evaluate the quality of the reads in a quick and easy way. The DNA and RNA was analyzed with [these](https://github.com/linneaferiksson/genome_analysis/tree/master/code/preprocessing) scripts/lines. 

The output from FastQC consists of multiple metrics on the quality, which I will discuss in detail on the Results and Discussion page. 

## Trimming
Trimmomatic (Bolger et al., 2014) was used to trim the reads. As an input one forward and one reverse read is needed. The output from Trimmomatic consists of four files: One forward paired, one forward unpaired, one reversed paired and one reversed unpaired. 

The following command was used to run Trimmomatic from the command line: 

`  java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -phred33 `
`sel2_SRR1719266.1.fastq.gz sel2_SRR1719266.2.fastq.gz /home/lier7407/genome_analysis/01_preprocessing/results_trimmomatic_rna_raw/output_forward_paired_rna_raw.fq.gz /home/lier7407/genome_analysis/01_preprocessing/results_trimmomatic_rna_raw/output_forward_unpaired_rna_raw.fq.gz /home/lier7407/genome_analysis/01_preprocessing/results_trimmomatic_rna_raw/output_reverse_paired_rna_raw.fq.gz /home/lier7407/genome_analysis/01_preprocessing/results_trimmomatic_rna_raw/output_reverse_unpaired_rna_raw.fq.gz LEADING:17 TRAILING:17 SLIDINGWINDOW:4:15 `

The specified parameters that was used here are: 
* PE, specifies that paired end data is used
* -phred33, sets the base quality encoding
* LEADING:17, cuts bases of the start of a read if it is below a threshold quality ( threshold=17 in the paper)  
* TRAILING:17, cuts bases of the end of a read if it is below a threshold quality ( threshold=17 in the paper)    
* SLIDINGWINDOW:4:15, starts scanning at the 5’ end of the read  with a 4 base window and cuts the read if the average quality within the window is less than the threshold (threshold = 15 in the paper)

FastQC was then used once again to check if the quality of the manually trimmed RNA reads had an improved quality or not compared to the pretrimmed RNA. 

# 2. DNA assembly
## SOAPdenovo
SOAPdenovo (Luo et al., 2012) is a method for short-read assembly that was used. It builds de novo draft assemblies for human-sized genomes, and it is designed to assemble Illumina GA short reads. 

A script and a configuration file was created to run SOAPdenovo. The configuration file consists of global information and contains blocks for each input library. At NCBI the sizes of the libraries could be found, which is represented in figure 1.

![](https://github.com/linneaferiksson/genome_analysis/blob/master/Skärmavbild%202019-05-31%20kl.%2021.23.46.png)
_Figure 1: Screenshot from NCBI of the library sizes_

To run SOAPdenovo this command was used:

`SOAPdenovo-127 merall -s soapdenovo_wgs.config -K 49 -R -o output_soapdenovo`


## GapCloser
GapCloser was used in order to close some of the gaps found in the output from SOAPdenovo. This was done to see if the quality of the assembly would improve. The command used to run GapCloser was this:

`GapCloser -b soapdenovo_wgs.config -b  output_soapdenovo.scafSeq -o output_soapdenovo.new.scafSeq -t 2 >> SOAPdenovo.log`

Unfortunately GapCloser did not work in my case, and due to time constraints I had to proceed with the first output from SOAPdenovo. 

# 3. Assembly evaluation
The evaluation of the genome assembly with SOAPdenovo was done with one of the output files (*.scafStatistics) and with MUMmerplot. The content of the *.scafSTatistics is discussed in "Results and discussion". 
 
## MUMmer
A MUMmerplot was created to visually assess the quality of the genome assembly. My genome assembly from SOAPdenovo was evaluated against the reference genome. MUMmer is used to rapidly align entire genomes. NUCmer is used to align several closely related nucleotide sequences.
I used both NUCmer and MUMmerplot to be able to compare the different assemblies. The script for this can be found in my "code" folder. 

# 4. Transcriptome Assembly
A transcriptome assembly was done to study the differential expression of the genes that could be involved in the development of the bat. True to time constraints once again, the assembly was only done on the paired end reads from Trimmomatic. 

## Trinity
Trinity is a program that combines three independent software modules: Inchworm, Chrysalis, and Butterfly. They are applied sequentially in order to process large volumes of RNA reads. 

The following command was used to run Trinity in the terminal:

`Trinity --seqType fq --max_memory 10G --left /home/lier7407/genome_analysis/01_preprocessing/results_trimmomatic_rna_raw/output_forward_paired_rna_raw.fq.gz --right /home/lier7407/genome_analysis/01_preprocessing/results_trimmomatic_rna_raw/output_reverse_paired_rna_raw.fq.gz --CPU 2 --output /home/lier7407/genome_analysis/trinity_output`

Multiple output files are produced by Trinity, but the one that's used further on in the genome annotation is the Trinity.fasta. 

# 5. Genome annotation
Once I had the de novo genome assembly and the transcriptome assembly I could continue on to the genome annotation.

The SOAPdenovo output *.scafSeq was supposed to be the input here together with the trinity.fasta file, however i didn’t get Maker2 to work with the output from SOAPdenovo so I proceeded with a subset of the reference genome as an input after some consulting with the TAs. 

## Maker2
To do the genome annotation I used MAKER2 according to the pipeline below. MAKER2 is a structural annotation pipeline used to predict what genetic elements the assembled genome encodes. 

MAKER does this by identifying repeats, aligning genome against ESTs and proteins, produces ab-initio gene predictions and synthesize that data automatically into gene annotations with quality values that are evidence-based. I used SNAP, Augustus and GeneMark as gene predictors, although Maker can use several gene predictors. 

My pipeline was based on this [guide](https://reslp.github.io/blog/My-MAKER-Pipeline/), but I had to do some minor alterations for it to work for me. The modified pipeline can be seen below, but for information about the exact commands that was used you can check out the linked guide above.


My pipeline:
1. Run maker -CTL with EST evidence in the maker_opts.ctl file
2. Train SNAP (first gene predictor) based on the results from step 1
3. Run “maker” with the generated SNAP-file in maker_opts.ctl 
4 & 5. Repeat step 2 and 3 - Failed
6. Train AUGUSTUS with the first output from SNAP (second gene predictor)
8. Train GeneMark (last gene predictor)
9. Run maker with evidence from SNAP, AUGUSTUS and GeneMark

MAKER outputs several files, some of them are listed below: 

* *.gff - all annotations and evidence alignments (GFF3 format)
* *.transcripts.fasta - Transcript sequences for MAKER produced gene annotations
* *.proteins.fasta - Protein sequences for MAKER produced gene annotations
* *run.log - Lets MAKER know what analyses need to be deleted, rerun, or can be carried over from a previous run
* theVoid.reference - A directory that contains raw output files from all MAKER programs

The most relevant file for this project and the one that will be used further on is the *.gff file.

# Differential expression
## 6. Mapping with TopHat
TopHat is a read-mapping algorithm used to align RNA sequencing reads to the genome assembly, or the reference genome in my case. This algorithm does not rely on known splice sites to find exon-exon splice junctions.

I ran TopHat twice:
1. Using all paired and unpaired reads at the same time
2. For each limb/developmental stage 
cs15 + forelimb, cs15 + hindlimb, cs16 + forelimb, cs16 + hindlimb, cs17 + forelimb, cs17 + hindlimb

To run TopHat you need Bowtie index files. These was created the first time I ran TopHat, which can be seen in the batch-script for it. The Bowtie index files were then used to run TopHat in the second batch script as well.  

The output consists of several files, but the accepted_hits.bam files from the second run are the only ones that will be used further on. These files contains a list of read alignments. However, the align_summary.txt provided a brief overview and confirmed that the program had ran without any errors.

## 7. Reads count with htseq-count
Htseq-count was then used to count how many reads maps to a gene. Unfortunately I discovered a bit too late that I had accidentally used the same accepted_hits.bam file as an input for all different developmental stages. Due to this it’s impossible to interpret if there are more differentially expressed genes in any of the developmental stages or limbs.  

Since my .gff file contained a fasta-part I had to remove it:

`head -9231 /home/lier7407/genome_analysis/maker_outputs/sel2_NW_015504334_copy.all.gff > /home/lier7407/genome_analysis/maker_outputs/sel2_NW_015504334_nofasta.all.gff`

The command used to run htseq-count from the command line:

`htseq-count -f bam -s no -t gene -i ID /home/lier7407/genome_analysis/7_tophat/Bam/accepted_hits.bam /home/lier7407/genome_analysis/maker_outputs/sel2_NW_015504334_nofasta.all.gff > /home/lier7407/genome_analysis/8_htseq/htseq_results.txt`

The output will consist of a table with counts for each feature, which is followed by special counters. The special counters provides information on which count reads that were not counted for any feature. This table is used in the next step. 


## 8. Differential expression analysis
The last step in the differential expression part of this project was to use the R package DESeq2 to look at differential expression.

I wanted to do a BLAST search for each predicted gene to identify and check if the predicted genes corresponded to any known genes. For this I would have used BLASTN to search in the nucleotide database using a nucleotide query.
In order to automate this process I tried to created these scripts:

* An R script to create table with bp start, end and length of a gene
* A python script to create a file with the genome in one line
* A script to run BLAST on the predicted genes
