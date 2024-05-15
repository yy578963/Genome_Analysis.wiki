1 Overview of the project


1.1 Goals 

Oxytetracycline is an important inhibitor of a couple of bacteria. Its biosynthetic processes are complex. Thus, industrial production mainly depends on classical mutants of Streptomyces rimosus. We want to reveal the key mechanism of the increase in oxytetracycline production by detecting difference between wild-type and hyperproducing strains from multiomics. 

1.2 Samples and Data

We have three types of samples. R7 is the wildtype strain. HP126 is the hyperproducer strain. DV3 is the null mutant strain. 
We have two type of DNA data and one type of RNA data. DNA short reads is generated form Illumina MiSeq. DNA long reads is generated from Nanopore. RNA reads is generated from Illumina NextSeq. RNA reads data has three repetition.

|       | R7  | HP126 | DV3 |
|-------|---------|---------|---------|
| DNA short reads  | SRR24413071  | SRR24413065  | SRR24413080  |
| DNA long reads  | SRR24413072  | SRR24413066  | SRR24413081 |
| RNA reads of sample A| SRR24516464  | SRR24516461 | SRR24516458 |
| RNA reads  of sample B| SRR24516463  | SRR24516460 | SRR24516457 |
| RNA reads  of sample C| SRR24516462  | SRR24516459 | SRR24516456 |

2 Analyses and Softwares 

```mermaid
graph TD;
    A[DNA short reads] -->|Quality Control| B[FastQC];
    A -->|Trimming| C[Trimmomatic];
    C --> |Quality Control| B[FastQC];
    
    E[DNA long reads] -->  |Assembly| T[FLYE];
    
    C --> |Map| G[BWA];
    T --> |Map| G[BWA];
    G --> |Polish| H[PILON];
    H --> |Evaluate| O[QUAST/MUMmerplot];
    H --> |Synteny comparison| P[BLAST];
    H --> |Annotate| I[PROKKA/eggNOGmapper];
    
    J[RNA reads data] --> |Quality Control| K[FastQC];
    J --> |Trimming| Q[Trimmomatic];
    Q --> |Quality Control| K[FastQC];
    Q --> |Map| L[BWA];
    L  --> |Features Counting| M[FeatureCounts/Htseq];
    M --> |Differential Expression Analyze| N[DESeq2];

```



3 Time plan

| Day      | hours  | Process | Status | Data Type | Software | Estimated Time|
|-------|---------|---------|---------|---------|---------|---------|
| 4/8 | ~ 2 min  | DNA short reads quality control  | complete  | Illumina |FastQC | ~ 15 min|
| 4/12 | ~ 6 min   | DNA short reads trimming  | complete | .fasta | Trimmomatic|< 5 min/sample (2 cores)|
| 4/12 | ~ 7 h  | DNA long reads assembly | complete | Nanopore| FLYE|2 h (2 cores)|
| 4/16 | ~ 10 s/~ 15 min | DNA mapping | complete | .bam |BWA|genome indexing: < 1 min (2 cores)/DNA paired-end reads: < 10 min (2 cores)|
| 4/17 | ~ 5 min  | DNA data polish | complete | .fasta | PILON|< 5 min (2 cores)|
| 4/18 | ~ 1 min/~ 1 min | DNA assembly evaluation | complete | .txt | QUAST/MUMmerplot| < 1 min (2 cores)/< 1 min (2 cores)|
| 5/2 | ~ 2 min  | DNA synteny comparison | complete | .txt |BLAST|< 1 min (2 cores)|
| 4/18 | ~ 1 h  | DNA annotation | complete| .gff | PROKKA|< 10 min (2 cores)|
| 4/12 | ~ 20 min  | RNA reads quality control | complete | Illumina| FastQC| ~ 15 min|
| 4/12 | ~ 35 min  | RNA reads trimming | complete | .fasta | Trimmomatic|< 15 min/sample (2 cores)|
| 4/18 | ~ 3 h | RNA mapping | complete | .bam |BWA|< 15 min/sample (2 cores)|
| 4/20 | ~ 3 min/ ~ 3 h | RNA features counting |complete| .txt |FeatureCounts/Htseq|< 5 min/sample (2 cores)/ ~ 30 min/sample (2 cores)|
| 4/26 | ~ 2 min  | RNA differential expression analysis | complete | .png |DESeq2|--|

4 Data management plan

````markdown
data/
├── reference_genome/
├── DNA_data/
│   ├── raw_data/
│   │   ├── long_reads/
│   │   └── short_reads/
│   ├── quality_controlled_data/
│   │   ├── before_trimming/
│   │   └── after_trimming/
│   ├── preprocessed_data/
│   ├── Assembled_data/
│   ├── Mapped_data/
│   ├── Polished_data/
│   ├── Evaluation_result/
│   │   ├── QUAST_result/
│   │   └── MUMmerplot_result/
│   ├── Synteny_comparison_result/
│   ├── Annotated_data/
│   │   ├── PROKKA_result/
│   │   └── eggNOGmapper_result/
├── RNA_data/
│   ├── raw_data/
│   ├── quality_controlled_data/
│   │   ├── before_trimming/
│   │   └── after_trimming/
│   ├── preprocessed_data/
│   ├── Mapped_data/
│   │   ├── R7_to_R7/
│   │   ├── HP126_to_R7/
│   │   └── DV3_to_R7/
│   ├── Features_Counting_result/
│   │   ├── FeatureCounts_result/
│   │   └── Htseq_result/
│   └── Differential_Expression_Analyze_result/
└── code/
    ├── quality_control/
    ├── preprocess/
    ├── assembly/
    ├── map/
    ├── polish/
    ├── assembly_evaluation/
    ├── annotate/
    ├── synteny_comparison/
    ├── differential_expression_analyze/
    └── features_counting/    
````


















































































































































































































































































































































































































































































































































































































































































































































































































