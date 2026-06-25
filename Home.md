# Overview of the pipeline

We describe the workflow step by. For more information about the specific version we use, please refer to the `workflow/envs` directory, which contains one YAML file per program that we use to create a conda environment per step. The pipeline should work on any POSIX-compliant system, but we have only tested it on Ubuntu 18.05.6 LTS. If you want more detailed information about every rule, the flags we use, and how to extend the pipeline, please refer to the Developer documentation. 

![alt text](rules.jpg "Rules")


## 1. Trimming reads and removing adapters

To trim reads and remove adapters, we use [Trim-Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/), which combines [Cutadapt](https://cutadapt.readthedocs.io/en/stable/) and [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastresults/qc/).

Output files:
- The trimmed reads: `results/trim_galore/*_{fwd, rev}.fq.gz`
- The individual FastQC reports: `results/trim_galore/reports/*_{fwd, rev}_trimming_report.txt`
## 2. Filtering reads

### 2.1 Filtering rRNA reads

We use [SortMeRNA](https://bioinfo.lifl.fr/RNA/sortmerna/) to filter out rRNA reads with the [SILVA SSURef_NR99](https://www.arb-silva.de/) database. After filtering out the rRNA reads, we use the unaligned reads to filter out the mRNA reads.

Output files:
- The rRNA reads: `results/sortmerna/SSU/*_{fwd, rev}.fq.gz`.
- The paired SortMeRNA log files: `results/sortmerna/SSU/*.log`.
- The unaligned reads (used in the mRNA filtering): `results/sortmerna/not_SSU/*_{fwd, rev}.fq.gz`.

### 2.2 Filtering mRNA reads

We use [SortMeRNA](https://bioinfo.lifl.fr/RNA/sortmerna/) to filter out mRNA reads with the [SILVA LSURef_NR99](https://www.arb-silva.de/) database.

Output files:
- The LSU reads: `results/sortmerna/LSU/*_{fwd, rev}.fq.gz`.
- The paired SortMeRNA log files: `results/sortmerna/LSU/*.log`.
- The not SSU and not LSU reads (the ones we are interested in): `results/sortmerna/not_LSU/*_{fwd, rev}.fq.gz`.
## 3. Quality control

- The multiqc report (you probably want to check this file, as it agglomerates the individual ones): `results/qc/trim_galore_multiqc.html`.
- The multiqc report: `results/qc/sortmerna_SSU_multiqc.html`.
- The multiqc report: `results/qc/sortmerna_LSU_multiqc.html`.

## 4. Reconstructing genes
### 4.1 Reconstructing rRNA genes

We use an algorithm based on [MetaRib](https://github.com/yxxue/MetaRib), which is a specific tool for reconstructing full-length ribosomal genes from meta-transcriptomics data. MetaRib uses [EMIRGE](https://github.com/csmiller/EMIRGE) to reconstruct the full length ribosomal genes. 

Output files:
- Decompressed raw data: `results/metarib/data/*_{fwd, rev}.fq`.
- The reconstructed ribosomal genes after processing: `results/metarib/final_contigs.fasta`.
- All the intermediate files and other outputs we don't need: `results/metarib`.

#### 4.1.1 Evaluating the reconstruction

We use [Quast](http://quast.sourceforge.net/) to evaluate the reconstruction.

Output files:
- The Quast report in different formats: `results/quast/report.txt`, `results/quast/report.pdf`, `results/quast/report.html`

### 4.2 Reconstructing mRNA genes

We use [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) to do a *de novo* assembly of the reads.

Output files:
- The Trinity assembly: `results/mRNA/trinity.Trinity.fasta`


## 5. Filtering non-coding RNA

We exclude non-coding RNA by using [cmsearch](http://eddylab.org/infernal/) with the [Rfam](https://rfam.xfam.org/) database. We claim that the remaining contigs of the assembly are mRNA contigs.

Output files:
- The mRNA contigs from the Trinity assembly (after filtering non-coding RNA): `results/mRNA/Trinity_contigs_ncrna_filtered.fasta`
- The research output: `results/mRNA/non_coding_rna/RFAM_cmsearch.{tbl,out}`.


## 6. Estimating the abundance of the reconstructed genes

We use [BWA](http://bio-bwa.sourceforge.net/) and [Samtools](http://www.htslib.org/) to map the reads to the reconstructed genes as a proxy for estimating their abundance. Check this [script](workflow/scripts/create_database_table.py) for more details in the post-processing of the mapping.

Output files:
- The BAM file with the mapping: `results/{rRNA,mRNA}/bwa/*_sorted.bam`.
- The stats of the mapping: `results/{rRNA,mRNA}/bwa/*_sorted.bam.idxstats`.
- Database with abundance, contigs and reads data: `results/{rRNA,mRNA}/database.db`.


## 7. Filtering low-abundance

We filter out low-abundance contigs to reduce lowly-expressed mapped reads or genes. The available normalization methods are RPM, RPKM, TPM and a modified RPKM.

Output files:
- The Trinity assembly (after filtering low-abundance contigs & non-coding RNA): `results/{rRNA, mRNA}/*_filtered.fasta`
- The exported filtered abundance table: `results/{rRNA,mRNA}/tsv/mapped_reads_{method}_{threshold}.tsv`.

### 7.1 Normalization methods
#### 7.1.1 RPM — Reads per Million mapped reads
Normalizes by the total number of mapped reads in the sample (per Million).

$$\text{RPM}_{i,j} = \frac{R_{i,j}}{ M_j}\times 10^6$$

where $R_{i,j}$ is the number of reads of sample *i* mapped to contig *j*, 

$$M_i=\sum\limits_{k=1}^n R_{i,k}$$

is the total number of mapped reads and $n$ is the number of contigs in the sample $i$.

#### 7.1.2 RPKM — Reads Per Kilobase per Million mapped reads
Normalizes by the contig length (in Kilobase), then by the total number of mapped reads in the sample (per Million).

$$\text{RPKM}_{i,j} = \frac{R_{i,j}}{ M_i} \frac{1}{L_j}\times 10^9$$

where  $L_j$ is the length of contig *j* (in base pairs). 

#### 7.1.3 RPKM* — Reads Per Kilobase per Million mapped reads (modified)
Normalizes RPKM multiplying by the average mapped read length 

$$\text{RPKM}^*_{i,j} = \frac{R_{i,j}}{ M_i} \frac{B_{i,j}}{L_j}\times 10^6$$

where  $B_{i,j}$ is the average length (in base pairs) of mapped reads for contig *j*. This normalization effectively describes the number of bases per million mapped bases.


#### 7.1.4 TPM — Transcripts Per Million
Normalizes first by the contig length, then by the sum of normalized reads in the sample (per Million).

$$
\text{TPM}_{i,j} = \frac{ \frac{R_{i,j}}{L_j} }{ \sum\limits_{k=1}^n \frac{R_{i,k}}{L_k} } \times 10^6
$$

### 7.2 Filtered mapped reads

From the raw data stored in the database, we run a query to filter out the contigs that satisfy the specified threshold and normalization method. We combine the information of the abundance table together with the contig length and average read length stored in the database. The filtered reads are only virtually stored and does not take up memory.

![alt text](database_view.jpg "Database view")



## 8. Annotation of the reconstructed genes

### 8.1 Taxonomic annotation of rRNA 
We annotate the reconstructed ribosomal genes using [crest4](https://github.com/xapple/crest4). This tool uses the Lowest Common Ancestor (LCA) algorithm to assign taxonomy after blasting the contigs to a custom database. The database comprises a manually curated SILVA NR SSU Ref v.138 version for Bacteria, Archaea, Metazoa, and Fungi and the PR2 v5.13 for protists. 

Output files:
- The blast output: `results/crest4/search.hits`.
- The annotated abundance table: `results/crest4/mapped_reads_exported.tsv`.
- A physeq object that you can open in Rstudio to start analyzing your data (check readRds documentation): `results/crest4/physeq.Rds`. You will probably need to add you own metadata (check the merge_phyloseq documentation). 

### 8.2 Functional and taxonomic annotation of the mRNA

Finally, we use [Diamond](https://github.com/bbuchfink/diamond) and the [AnnoTree](https://journals.asm.org/doi/10.1128/msystems.01408-21) database to annotate the mRNA contigs.

1. We assign taxonomic annotation to the mRNA contigs using the Lowest Common Ancestor (LCA) algorithm (of course, only when the reference protein has a taxonomic annotation).
2. We assign functional annotation to the mRNA contigs by using the best hit of the reference protein.

Output files:
- The Diamond output in tabular format: `results/annotree/diamond_output.tsv`.
- The annotated file with Brite, KEGG, INTERPRO2GO and taxonomic annotation: `results/annotree/annotated.tsv`.


