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

These values are extracted from the regular BLAST output by **TODO FIX LINK** [a parser](). Here's an excerpt of a typical BLASTN output, with the extracted field names added between round brackets and suffixed with a colon:

```
> (id1:)DRR001369.139710 (id2:)GEKBKKN08JJ5PQ length=(length:)777
Length=777

 Score = (score:)1376 bits ((length2:)745),  Expect = (e_value:)0.0
 Identities = (identities:)745/745 (100%), (gaps:)Gaps = 0/745 (0%)
 Strand=(strand:)Plus/Plus
```