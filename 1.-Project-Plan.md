## Aim
This project will try to partially replicate the results of Tean Teh _et al._'s paper 'The draft genome of tropical fruit durian (_Durio zibethinus_)'. It will perform a genome assembly of the durian plant using PacBio reads and correct the assembly with Illumina reads. Additionally, expression analysis will be performed.

## Workflow
1. Reads preprocessing:  
To avoid errors during analysis, the quality of the gathered data has to be checked. However, the assembler that will be used already has quality assurance built in. Additionally, the available data is already trimmed, so there is no need to do that manually either.
2. Genome assembly:  
Assembly will be done in CANU. CANU is a _de novo_ whole-genome shotgun assembler designed for long reads. As the Durian genome is not yet known, the reference genome is not available. Therefore, _de novo_ assembly is required. The WGS data set of PacBio long reads will be used to create the first assembly.
3. Assembly correction:  
Creating a _de novo_ assembly will undoubtedly cause some uncertainties in the sequence. One can try to fill in the gaps and create a more stable assembly by running Pilon. Pilon is a tool that is capable of improving assemblies using both long and short reads. Adding the WGS data set of Illumina short reads to the previously found assembly can improve the sequence.
4. Assembly quality control:  
To check the quality of our assembled sequence, QUAST will be run. If the quality of the assembly turn out to be very low, the assembly may be run again. Alternatively, the results may be published with the relevant alerts. 
5. Annotation:  
To annotate the assembled sequence, the BRAKER pipeline will be used. It requires genomic and RNA-seq data to generate full structure annotations.
6. Expression analysis:  
Gene expression is measured in the difference in reads between genes. First, the reads need to be mapped to the sequence. STAR will be used to map the RNA-seq data. Afterwards, the reads will be run through the R package DESeq2, which will test for differential expression. 

Suggested extra analyses:
- Assembly with different parameters.
Self explanatory: Run the CANU assembly with different parameters.
- Deeper analyses of differential expression analyses: e.g. different comparisons.
- Transcriptome assembly.  
The Trinity assembler works with RNA-seq data. It performs a _de novo_ reconstruction of transcriptomes. The RNA-seq files may be run through Trinity to form the transcriptomes.

| Tool | Estimated time | Optional |
| ---- | -------------- | -------- |
| CANU | 17 hours  | No |
| Pilon | 30 min  | No |
| Quast | 15 min  | No |
| RepeatMasker | Variable  | Yes |
| Trinity | 6 hours  | Yes |
| BRAKER | Variable  | No |
| STAR | 15 min  | No |
| DESeq2 | Variable  | No |

## Data

## Organization
Raw data, modified data, results and code will each be kept in separate folders in this repository. Each generated file will be dated, and output files will mention the tool in their name. GitHub will track contributions and changes made by different users, if applicable.