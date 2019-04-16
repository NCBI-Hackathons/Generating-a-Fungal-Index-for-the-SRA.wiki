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
* Assembly type [de novo, reference guided]
* Median depth of coverage by reads of contig [int]
* Length [int]
* Covered length from hit [int]
* NCBI taxonomy id by kmer [int]
* NCBI taxonomic species by kmer [string]
* Unique kmer hits [int]
* Species for reference-guided assembly [string]
* Accession for subject in blastn [string]
* NCBI taxonomy id for subject in blastn [string]
* Percent identity of blastn hit [float]
* Evalue of blastn hit [float]
* Bit score of blastn hit [float]
* Length of blastn hit [int]

# Enriching the Index

Adding additional metadata or related data to the index can provide useful scientific context to the search results.  It's possible to add fields to the index from SRA metadata, and/or via connection to other data sources. See [the provided Jupyter notebook](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/blob/master/jupyter_notebook/explore_blast_output.ipynb) for details.

## Implementation guidance

The Jupyter notebook mentioned above loads the BLAST output as a Pandas dataframe. You can add columns to this dataframe by defining a function with such a signature:

```python
def custom_function(id1, id2, length, score, length2, e_value, identities, gaps, strand):
  """ Describe """
  custom_field_value = ...
  return custom_field_value
```

Once defined, this function can be _applied_ to the dataframe and will appear as a new column:

```
blast_output['custom_field'] = blast_output.apply(lambda x: custom_function(parameters), axis=1)
```

## Metadata Resources
* [SRAdb (SQLlite - 2.5GB download)](https://s3.amazonaws.com/starbuck1/sradb/SRAmetadb.sqlite.gz)
* [BioSample (xml - 790MB download)](https://www.ncbi.nlm.nih.gov/public/)
* [Ensembl (REST API)](http://rest.ensembl.org/)