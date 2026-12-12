# !/bin/bash

\# using wget to download the raw reads

wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR135/059/SRR13554759/SRR13554759_1.fastq.gz

wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR135/059/SRR13554759/SRR13554759_2.fastq.gz

\# using mkdir to create files where outputs will be directed into

mkdir qc/

mkdir assembly/

mkdir trim/

mkdir AMR/

\# running fastqc for quality control on the rawreads

fastqc SRR13554759_1.fastq.gz -O qc/

fastqc SRR13554759_2.fastq.gz -O qc/

\# trim the reads using fastp to remove low-quality bases and adapters

fastp -i qc/SRR13554759_1.fastq.gz -I qc/SRR13554759_2.fastq.gz -o trim/SRR13554759_1.trim.fastq.gz -O trim/SRR13554759_2.trim.fastq.gz

\# assembling the trimmed reads into contigs using SPAdes.py

spades.py -1 trim/SRR13554759_1.trim.fastq.gz -2 trim/SRR13554759_2.trim.fastq.gz -o assembly

\# detect antimicrobial resistance genes using abricate

abricate assembly/contigs.fasta > AMR/resistance_report.txt

done