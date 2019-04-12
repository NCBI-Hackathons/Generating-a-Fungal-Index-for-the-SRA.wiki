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

The result file can be downloaded **TODO: HOW?**. It contains what you would expect from a BLAST output, except the alignments themselves, namely:

- matching sequence identifiers
- length
- score
- e-value, identity
- number of gaps, strand, etc.

These values are extracted from the regular BLAST output by a parser. Below, the extracted field names added between round brackets and suffixed with a colon:

```
> [id1]DRR001369.139710[/id1] [id2]GEKBKKN08JJ5PQ[/id2] length=[length]777[/length]
Length=777

 Score = [score]1376 bits ([length2]745),  Expect = [e_value]0.0
 Identities = [identities]745/745 (100%), [gaps]Gaps = 0/745 (0%)
 Strand=[strand]Plus/Plus
```

Would be parsed as:

- `id1`: `DRR001369.139710`
- `id2`: `GEKBKKN08JJ5PQ`
- `length`: `777`
- `identities`: `745/745`
- `gaps`: `0/745`
- `strand`: `Plus/Plus`