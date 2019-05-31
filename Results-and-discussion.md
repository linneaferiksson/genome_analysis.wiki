In here I discuss the results I got from the methods described on the "Methods" page. All my result files can be found in my "outputs" folder. If any relevant output file is missing it's probably because the file is too large to upload. 

# Preprocessing

![](https://github.com/linneaferiksson/genome_analysis/blob/master/outputs/01_preprocessing/fastqc_rna_raw.png)
_Figure 1: A graph from FastQC showing the statistical quality metrics for the raw untrimmed RNA_

Here we can see a graph from FastQC on the raw untrimmed RNA data. The graph show multiple quality score statistics for each base position. 

For each position a BoxWhisker type plot is drawn. The elements of the plot are theese:
* The central red line inside the box is the median value
* The yellow box represents the inter-quartile range (25-75%)
* The upper and lower whiskers represent the 10% and 90% points
* The blue line represents the mean quality

The y-axis shows the quality scores where a higher score indicates a better base call. The y axis is divided colored blocks representing very good quality calls (green), calls of reasonable quality (orange), and calls of poor quality (red). It is common to see base calls falling into the orange area towards the end of a read since the quality of calls often degrades further into the read.  

As we can see, the quality on the raw untrimmed RNA could be better. Trimming the data can affect the reads quality, since trimming the data removes parts of the reads with low quality while preserving longer parts with higher quality. That is why I analysed the pretrimmed RNA, and trimmed the raw RNA with Trimmomatic. 

![](https://github.com/linneaferiksson/genome_analysis/blob/master/outputs/01_preprocessing/pretrimmed_fastqc_rna.png)
_Figure 2: Graph from FastQC showing the statistical quality metrics for the pretrimmed RNA data_
![](https://github.com/linneaferiksson/genome_analysis/blob/master/outputs/01_preprocessing/trimmomatic_fastqc_rna_raw.png)
_Figure 3: Graph from FastQC showing the statistical quality metrics for the manually trimmed RNA data_

Figure 2 shows the quality on the pretrimmed RNA data, and figure 3 shows the quality on the data that I trimmed with Trimmomatic. As we can see the quality has improved for the manually trimmed RNA.

The improvements done by trimming with Trimmomatic:
* Per tile sequence quality
* Per base sequence content
* Kmer content
* Per sequence GC content

## The Per base sequence content
![](https://github.com/linneaferiksson/genome_analysis/blob/master/outputs/01_preprocessing/Perbaseseqcont_pretrimmed.png)
_Figure 4: Graph from FastQC showing the per base sequence content for the pretrimmed RNA data_
![](https://github.com/linneaferiksson/genome_analysis/blob/master/outputs/01_preprocessing/Perbaseseqcont_trimmomatic.png)
_Figure 5: Graph from FastQC showing the per base sequence content for the manually trimmed RNA data_


This provides information on the percentage of bases that is called for at each position. In a good base sequence content the proportion of the four bases should be constant and each base should be represented approximately 25% of the time. As we can see on the graph to the left, the pretrimmed RNA doesn’t live up to this requirement as good as the manually trimmed RNA to the right. 

Another criteria is that the amount of A and T should be equal, and the same goes for the amount of C and G. The manually trimmed RNA seems to have perfomed better here as well. 

A warning sign here is if the difference between A and T or C and G at each position is larger than 10%. A failure has occurred if the difference between A and T or C and G exceeds 20% at any position. 

# Genome assembly evaluation

After the preprocessing and the quality controls it was time to do a genome assembly out of the reads with SOAPdenovo. The output files I analysed were these ones:

* *.contig: contig sequences without using mate pair information
* *.scafSeq: scaffold sequences
* *.scafStatistics: statistical information on the final scaffolds and contigs

## Assembly evaluation based on the output file
![](https://github.com/linneaferiksson/genome_analysis/blob/master/outputs/2_SOAPdenovo_outputs/scafStat.png)
_Figure 6: A screenshot of the *.scafStatistics file showing the N50 value_

One way to evaluate the quality of the assembly is to check the N50-value. However, it's hard to interpret the quality with only one assembly since the N50 value needs to be compared against another assembly to assess if it is good or bad. Ideally I would have done another genome assembly, perhaps with SPAdes, and compare the outputs. In that case I would have been able to compare the N50 values from both outputs to assess the quality of both assemblies. To get a better understanding of the quality on my assembly with SOAPdenovo I compared my N50 value against the [results](https://www.ncbi.nlm.nih.gov/assembly/GCA_001595765.1?fbclid=IwAR0-04Uv6PCDJNuSSyx0nRTqJiULnzrHeN9nH_Jmehyx7Zpv7ICCOChl6go) the authors got according to NCBI. The N50 value I got is very low compared to the N50 value the authors got. Generally, a high N50 is good since it's usually considered better to have fewer and longer contigs, so this implies that the quality of my assembly can be improved. 

We can also see that there is a high number of gaps (N) in the assembly. I tried to use GapCloser to see if that would improve the quality of my assembly, but i didn’t manage to get it to work. However, GapCloser could have improved the result since gaps caused by repeats can be solved with reads longer than the repeat and/or paired reads. Due to time constraints I had to proceed with this assembly even though the quality could have been better.

## Assembly evaluation with MUMmerplot
I also used MUMmer to evaluate the genome assembly from SOAPdenovo against the reference genome. 

![](https://github.com/linneaferiksson/genome_analysis/blob/master/outputs/3_MUMmer/soapdenovo_assembly_validation.png)
_Figure 7: A plot of the assembled genome compared against the reference genome. On the x-axis we have the reference genome and on the y-axis we have the genome assembly from SOAPdenovo._

Lines or dots are plotted if the assemblies match, where red represents a forward match and blue represents a reverse match. A single red line represents perfectly identical sequences. A red dot indicates a forward match, and a blue dot indicates a reversed match.

By looking at this plot we can tell that this assembly is not perfect. Scaling the plot differently could have made it easier to interpret it since it could have revealed more dots and perhaps a not so straight line. Right now there are some dots laying on top of each other. Redoing the genome assembly and tuning the parameters could have improved the assembly, and redoing the assembly with another software could possibly improve the assembly as well. Due to the time limit for this project it was not possible.  

# Annotation

Common problems when working with eukaryotic genomes: 

* Larger and more complex than prokaryote genomes
* Contains a lot of non-coding DNA
* Alternative splicing
* Contains a lot of repeats
* Repeats longer than the read length creates gaps in de novo assemblies

These factors, and many more, could lead to lower quality when assembling the genome. This affects the genome annotation, due to the "garbage in -> garbage out" principle. What I mean with this is that making a genome annotation on a poorly assembled genome most likely produces a bad genome annotation. Since my assembly could be improved, I didn't expect my annotation to be extraordinary. 

# Differential expression analysis

From TopHat I got these read mapping rates:
* CS15 forelimb: 70.2%
* CS15 hindlimb: 66.0%
* CS16 forelimb: 66.2%
* CS16 hindlimb: 64.6%
* CS17 forelimb: 67.9%
* CS17 hindlimb: 68.6%

The overall read mapping rate above seems to be lower than the one described here: https://www.ncbi.nlm.nih.gov/genome/annotation_euk/Miniopterus_natalensis/100/
 
For the reads count I got the same result for all developmental stages and limbs since I accidentally used the same accepted_hits.bam input file for all different read counts. 

Due to confusion in the lab manual (this step was described as "variable") and miscommunication with the TA's I skipped the last step (DESeq2) at first. The day before the deadline I found out that I had to do this step, but unfortunately I did not get this to work. This made the biological interpretation harder, since this last step would have made it easier to interpret my results. 

# Biological interpretation and conclusion

The last step was to do a biological interpretation of my results. In the paper they found out that there is a lot of differentially expressed genes in the fore limb at all developmental stages that could affect the development of the bat wing. If i would have been able to interpret my results it might have indicated something similar to their result. 

If i would continue working with this project now the next step could be:
* Redo htseq with the right input files
* Try to get dseq to work
* Do another genome assembly with Spades instead of SOAP and compare the results
* Tune the parameters in every method/software 
* Do the annotation with EggNOG as well
* Do mapping of ChIP-seq reads
* Analyse long non-coding RNAs
* Compare the expressed genes in hindlimb and forelimb for every developmental stage to locate differences in expression


Some conclusions after this project is that it’s very time consuming to work with projects like this, and that the most time consuming part for me was to trouble shoot. Overall, I have learned a lot from this project even though there was a lot of problems. 