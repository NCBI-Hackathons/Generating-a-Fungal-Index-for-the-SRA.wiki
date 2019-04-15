# Overview

The UI described below enables search of the SRA. BLAST will be executed on a network of distributed computers, to provide near-real time results.

## Hackathon Dataset

For the hackathon, we have only a subset of the SRA. The list of loaded accessions/runs is available in a [dataset.xlsx file in the repository](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/blob/master/dataset.xlsx).

# WebUI

**Web UI is available at https://find.bio/fair/** 

(access is public during the Hackathon)

![(screenshot)](https://drive.google.com/file/d/1HENEPdaUAmEwWN1k3nMOaJk0huzHaF9Q/view?usp=sharing)

## Input

- The web UI allows you to run BLAST searches (blastn, tblastn) on a subset of SRA as described above.
- The web UI is a gateway to the compute system which runs BLAST jobs on thousands of computers, allowing multiple parallel queries to use the same resources efficiently.
- To use the web UI, access it using the link above. Explore the available batches, or submit your own using a "new batch" button. When creating a new batch, input a name for your run (there will be multiple batches running, so choose one that is descriptive for both you and other participants). Enter your query in FASTA format, and any additional Blast command line parameters you need (optional).

## Output

The result file can be downloaded by using the download button in the UI. It contains what you would expect from a BLAST output, except the alignments themselves, namely:

- matching sequence identifiers
- length
- score
- e-value, identity
- number of gaps, strand, etc.

The results file will be updated as the results come in, so you can start looking into your results without waiting for the entire job to finish. This should let you iterate faster.

These values are extracted from the regular BLAST output by [a parser](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/blob/master/blast_output_parser/blast_output_parser.py). Below, the extracted field names are between square brackets:

```
[...]
> [id1]DRR001369.139710[/id1] [id2]GEKBKKN08JJ5PQ[/id2] length=[length]777[/length]
Length=777

 Score = [score]1376[/score] bits ([length2]745[/length2]),  Expect = [e_value]0.0[/e_value]
 Identities = [identities]745/745[/identities] (100%), [gaps]Gaps[/gaps] = 0/745 (0%)
 Strand=[strand]Plus/Plus[/strand]
[...]
```

Would be parsed as:

- `id1`: `DRR001369.139710`
- `id2`: `GEKBKKN08JJ5PQ`
- `length`: `777`
- `identities`: `745/745`
- `gaps`: `0/745`
- `strand`: `Plus/Plus`