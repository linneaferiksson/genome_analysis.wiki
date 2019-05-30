In order to run the methods and scripts named here, the correct modules needs to be loaded. This can be done with this command:
> module load <name of the module>

Commonly used modules for these methods are <bioinfo-tools> and <samtools>. 
# 1. Preprocessing
## FastQC
FastQC (Andres S., 2010) was used to evaluate the quality of the reads in a quick and easy way. The dna and rna was analyzed with [these](https://github.com/linneaferiksson/genome_analysis/tree/master/code/preprocessing) scripts/lines. 

## Trimmomatic
Trimmomatic (Bolger et al., 2014) was used to trim the reads. As an input one forward and one reverse read is needed. The output from Trimmomatic consists of four files: One forward paired, one forward unpaired, one reversed paired and one reversed unpaired. 

The specified parameters that was used here are: 
* PE, specifies that paired end data is used
* -phred33, sets the base quality encoding
* LEADING:17, cuts bases of the start of a read if it is below a threshold quality ( threshold=17 in the paper)  
* TRAILING:17, cuts bases of the end of a read if it is below a threshold quality ( threshold=17 in the paper)    
* SLIDINGWINDOW:4:15, starts scanning at the 5’ end of the read  with a 4 base window and cuts the read if the average quality within the window is less than the threshold (threshold = 15 in this case)