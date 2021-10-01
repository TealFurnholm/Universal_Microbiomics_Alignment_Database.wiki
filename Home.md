## Purpose

I've created this repository so that anyone can create or update a highly curated, Universal Reference Database for any microbiome meta-'omics studies.

## What I mean by "Universal"
* All domains of life and forms of sequences included: Bacteria, Archaea, Eukaryota, Mona (viruses, phages, plasmids, transposons...etc).
* Useable for host and meta-transcriptomes, proteomics, and metagenomes
* Useable for metabolomics by linking protein reaction annotations to a co-created Compound Database
* Community functions and phylogeny directly linked

## Creation Overview
1. Download specific UniProt information - unfortunately has to be done manually
2. Run 
3. 

## Add transporter class database proteins
Currently there are only 475,311 annotated TCDB out of 275M+ proteins in the UR100. Align the UNIREF100 proteins to the TCDB proteins results in 46,779,923 aligned transporters.
```
~/diamond blastp -d tcdb.dmnd -q uniref100.fasta.gz -o UR100vsTCDB.m8 --query-cover 50 --top 0.5 --threads 20 --strand both -f 6 qseqid qlen sseqid slen qstart qend sstart send evalue pident mismatch qcovhsp scovhsp;
```


