# Overview

The UI described below enables search of the SRA. BLAST will be executed on a network of distributed computers, to provide near-real time results.

## Hackathon Dataset

For the hackathon, we have only a subset of the SRA.  [describe]

# WebUI

## Input

- **TODO what it does**
- **TODO how it does it**
- **TODO how to use it (URL of Search UI - screenshot + instructions)**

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