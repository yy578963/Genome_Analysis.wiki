1 Project background

I did the project with the paper  _Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer_. Oxytetracycline inhibits a wide range of bacteria and is industrially important. The underlying biosynthetic processes are complex and hinder rational engineering, so industrial manufacturing currently relies on classical mutants for production. This paper aims to reveal fundamental mechanisms that drive hyperproducing strains of S. rimosus to produce oxytetracycline. 

2 Methods

The pipeline is shown in project planning and its correspondent codes have been uploaded.

3 Results

3.1 DNA short reads quality control and trimming

The DNA short reads raw data have a relatively high quality, per base sequence quality is always higher than 20 before trimming. After trimming, some end part has been removed, per base sequence quality is always higher than 26, most part is higher 30. And also, around 60k reads with low quality have been discarded. 

3.2 DNA long reads assembly

For mutant strains HP126 and DV3, I get 4 contigs. For wild strain R7, I get 2 contigs.

3.3 DNA data mapping

Around 99.97% reads map back to my contigs.

3.4 DNA data polish

All three genome are confirmed at least 99.92% by the reference. Pilon corrects around 40 SNPs.

3.5 Assembly evaluation

From MUMmerplot, almost all the comparison results have a percentage of identity which is higher than 80%, but some of comparison results have a low coverage rate. From QUAST, contigs total length and largest length are close to each other, this shows that the assembly has high integrity and continuity, and basically it is assembled very complete. The GC content matches the reference genome. N50 and NG50 are the same length as the maximum contig, indicating that most of the content of the genome is in this contig. No misassemblies are detected. Assembly covers 99.999% of the reference genome.

3.6 Synteny comparison 

The comparison coverage rate is 99%, and the similarity is also 99.99%, this means synteny does exit. But I temporaryly cannot visualize it.

3.7 Annotate

I used PROKKA to detect. I found a lot of CDS and vey small amount of rRNA, tRNA, tmRNA. I totally found 8531 features, including 8412 CDS, 21 rRNA, 94 tRNA, 1 tmRNA, 3 unknowns. Authors found 8534 genes. At the same time, 4658 genes are annotated as ‘hypothetical protein’. 

3.8 RNA reads data quality control and trimming

Per base sequence quality doesn't change after trimming, all is higher than 32. In trimming part around 600k reads have been discarded. Overrepresented sequences and sequence duplication levels failed in quality control, but this fits with our goal of finding overexpressed genes.

3.9 RNA mapping 

At least 99.59% reads have been mapped. No secondary alignments. Little supplementary alignments. No duplicates. Small number of reads for cross-chromosome alignment and single-ended alignment. Very higher properly paired reads. These results means that data has a very high quality.

3.10 Features Counting

8412 features have been record by both FeatureCounts and Htseq. 

3.11 Differential Expression Analyze
First, I use DEseq R package to pre-process data. Filter the genes with the gene expression count in all samples to 0. Then use DESeq()  to estimate of discreteness of gene expression level, build a model, calculate log2 fold change, adjusted p-value. 

Second, I draw the PCA plot using the count result from both tools. Form the plot, it is easy to see some features exist to distinguish DV3, R7 and HP126.
The plots are stored under images/.

Then, I draw the volcano plot between DV3/R7 and HP126/R7, I can find a lot of gene have changed their expression level. 
The plots are stored under images/.

Finally, I draw the heatmap together will these 3 strains after choosing the top 30 genes with the most significant changes. 
![1](images/FeatureCounts_All_heatmap.png)
|:--:|
| FeatureCounts all heatmap |


Another heatmap plot is stored under images/.


4 Conclusion

From the DNA short reads quality control and trimming to RNA mapping, it turns out that we have a very good data set for differential expression analysis. 

From the heatmap, we can find that the differences between wild type R7 and two mutant types mainly concentrated top 14 genes. So we draw conclusions, the mutation method has led to the expression of these genes' expression mutations.

Null and high-product mutations are similar in the top 14 genes. It is hard to distinguish them only from the top 14. We can find OKNEPMEG_02319 has the maximum difference. And also, OKNEPMEG_08417, OKNEPMEG_06082, OKNEPMEG_06399 are also easy to  distinguish them. So we can conclude that these are the genes that cause null mutations and high-product mutations are OKNEPMEG_02319 and other genes that can help us to distinguish.

Another heatmap has a similar result. Top 9 genes can be used to distinguish wild type R7 and two mutant types. If we need to distinguish two mutant types, we need to combine OKNEPMEG_01083, OKNEPMEG_02019 and so on. 

All genes I found here may play a more or less role in oxytetracycline synthesis, making the HP126 strain highly produce.

