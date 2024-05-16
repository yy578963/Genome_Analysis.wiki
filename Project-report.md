1 Project background

I did the project with the paper  _Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer_. Oxytetracycline inhibits a wide range of bacteria and is industrially important. The underlying biosynthetic processes are complex and hinder rational engineering, so industrial manufacturing currently relies on classical mutants for production. This paper aims to reveal fundamental mechanisms that drive hyperproducing strains of S. rimosus to produce oxytetracycline. 

2 Methods

The pipeline is shown in project planning and its correspondent codes have been uploaded.
3 Results

3.1 DNA short reads quality control and trimming

The DNA short reads raw data have a relatively high quality, per base sequence quality is always higher than 20 before trimming. After trimming, some end part has been removed, per base sequence quality is always higher than 26, most part is higher 30. And also, around 60k reads have been discarded.

3.2 DNA long reads assembly

For HP126 and DV3, I get 4 contigs. For R7, I get 2 contigs.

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

At least 99.59% reads have been mapped. No secondary alignments. Little supplementary alignments. No duplicates. Small number of reads for cross-chromosome alignment and single-ended alignment. Very higher properly paired reads. These results means that data is very high.

3.10 Features Counting

8412 features have been record by both FeatureCounts and Htseq. 

3.11 Differential Expression Analyze
First, I draw the PCA plot to the count result from both tools. Form the plot, it is easy to see some features exist to distinguish DV3, R7 and HP126.
![Htseq_all_PCA](images/Htseq_All_PCA.png)
|:--:|
| Htseq all PCA |
![FeatureCounts_All_PCA](images/FeatureCounts_All_PCA.png)
| FeatureCounts_all_PCA |

Second, I draw the volcano plot between DV3/R7 and HP126/R7, I can find a lot of gene have changed their expression level. 
![3](images/FeatureCounts_DV3_to_R7_valcano.png)
|:--:|
| FeatureCounts DV3 to R7 valcano |
![4](images/Htseq_DV3_to_R7_valcano.png)
| Htseq DV3 to R7 valcano |
![4](images/FeatureCounts_HP126_to_R7_valcano.png)
| FeatureCounts HP126 to R7 valcano |
![d](images/Htseq_HP126_to_R7_valcano.png)
| Htseq HP126 to R7 valcano |

Finally, I draw the heatmap together will these 3 strains after choosing the top 30 genes with the most significant changes. 

4 Conclusion

5 Discussion