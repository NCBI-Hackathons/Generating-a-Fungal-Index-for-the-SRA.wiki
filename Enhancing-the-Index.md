# Current Index

The current system returns the following fields for each BLAST search:
* id1 _(*ex, DRR001369.139725)_
* id2 _(*ex, GEKBKKN08I5SM9)_
* length
* score
* length2
* e_value
* identities
* gaps
* strand

# Enhancing the Index

It may be useful to enrich this index with metadata and/or related data.  For instance, the index for NCBI's previous [Virus Discovery Project](https://github.com/NCBI-Hackathons/VirusDiscoveryProject) included the following:

* Metagenome SRR accession [string]
* Contig name [string]
* Assembly type [denovo, reference guided]
* Median depth of coverage by reads of contig [int]
* Length [int]
* Covered length from hit [int]
* NCBI taxonomy id by kmer [int]
* NCBI taxonomic species by kmer [string]
* Unique kmer hits [int]
* Species for reference-guided assembly [string]
* Accession for subject in blastn [string]
* NCBI taxonomy id for subject in blastn [string]
* Percent idendity of blastn hit [float]
* Evalue of blastn hit [float]
* Bit score of blastn hit [float]
* Length of blastn hit [int]

# Enriching the Index

## Template function

```python
def field_name(id1, id2, length, score, length2, e_value, identities, gaps, strand):
  """ Describe """
  field_value = ...
  return field_value
```