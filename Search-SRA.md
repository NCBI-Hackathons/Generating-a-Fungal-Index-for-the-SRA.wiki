# Overview

The web UI is a gateway to a compute system running BLAST on a network of thousands of computers, allowing multiple parallel queries to use the same resources efficiently.

## Hackathon Dataset

For the hackathon, we have only a subset of the SRA: "WGS-Metagenomic Datasets with several 32-mers that match exactly to unique fungal sequences".

* List of loaded accessions/runs: [dataset.xlsx](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/blob/master/data/dataset.xlsx) *(note: two Excel sheets in the workbook)*
* List of executed queries: ftp://ftp.ncbi.nlm.nih.gov/refseq/TargetedLoci/Fungi/fungi.ITS.fna.gz ([mirrored in the repository](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/blob/master/data/fungi.ITS.fna.gz)). 10400 runs.

# WebUI

**Web UI is available at https://find.bio/fair/** 

(access is public during the Hackathon)

## Input

- The web UI allows you to run BLAST searches (currently blastn and tblastn) on SRA data (currently the subset of SRA described above).
- To use the web UI, access it via the link above. Explore the available batches, or submit your own using a "new batch" button. When creating a new batch, input a name for your run (there will be multiple batches running, so choose one that is descriptive for both you and other participants). Enter your query in FASTA format, and any additional Blast command line parameters you need (optional).

## Output

The result file can be downloaded by using the download button in the UI. It contains what you would expect from a BLAST output, except the alignments themselves, namely:

- matching sequence identifiers
- length
- score
- e-value, identity
- number of gaps, strand, etc.

The results file will be updated as the results come in, so you can start looking into your results without waiting for the entire job to finish. This should let you iterate faster.

The output file is using the standard BLAST output format (`-outfmt 6` command line parameter).