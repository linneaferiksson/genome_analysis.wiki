In here I discuss the results I got from the methods described on the "Methods" page.

# Preprocessing

BILD PÅ RAW RNA

Here we can see a graph from FastQC on the raw untrimmed RNA data. The graph show multiple quality score statistics for each base position. 

For each position a BoxWhisker type plot is drawn. The elements of the plot are theese:
* The central red line inside the box is the median value
* The yellow box represents the inter-quartile range (25-75%)
* The upper and lower whiskers represent the 10% and 90% points
* The blue line represents the mean quality

The y-axis shows the quality scores where a higher score indicates a better base call. The y axis is divided colored blocks representing very good quality calls (green), calls of reasonable quality (orange), and calls of poor quality (red). It is common to see base calls falling into the orange area towards the end of a read since the quality of calls often degrades further into the read.  

As we can see, the quality on the raw untrimmed RNA could be better. Trimming the data can affect the reads quality, since trimming the data removes parts of the reads with low quality while preserving longer parts with higher quality. That is why I analysed the pretrimmed RNA, and trimmed the raw RNA with Trimmomatic. 

BILD PÅ PRETRIMMED OCH PÅ BILD PÅ TRIMMED MED TRIMMOMATIC

To the left we have the quality on the pretrimmed RNA data, and to the right wwe have the quality on the data that I trimmed with Trimmomatic.
As we can see the quality has improved for the manually trimmed RNA.

The improvements done by trimming with Trimmomatic:
* Per tile sequence quality
* Per base sequence content
* Kmer content
* Per sequence GC content

## The Per base sequence content

BILDER PÅ PER BASE SEQUENCE CONTENT

This provides information on the percentage of bases that is called for at each position. In a good base sequence content the proportion of the four bases should be constant and each base should be represented approximately 25% of the time. As we can see on the graph to the left, the pretrimmed RNA doesn’t live up to this requirement as good as the manually trimmed RNA to the right. 

Another criteria is that the amount of A and T should be equal, and the same goes for the amount of C and G. The manually trimmed RNA seems to have perfomed better here as well. 

A warning sign here is if the difference between A and T or C and G at each position is larger than 10%. A failure has occurred if the difference between A and T or C and G exceeds 20% at any position. 

# Genome assembly

# Assembly evaluation

# Transcriptome assembly

# Annotation

# Differential expression analysis

# Biological interpretation