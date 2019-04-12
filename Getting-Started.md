# Overview
[to come] 

# Agenda
1. Introductions
1. Set up
1. Walkthrough / Demo
1. Discuss goals for the day
1. _Make stuff_

# Getting Set up

There are a few things you'll want to set up on your machine to get started:
* [Python](https://www.python.org/downloads/) (3.3 or greater; ideally 3.6 or greater) (you can manage different versions of Python easily with [pyenv](https://github.com/pyenv/pyenv/))
* Install [Jupyter Notebook](https://jupyter.org/install)
* Download the compressed SQLite3 database containing SRA metadata (*note: requires at least 40GB or more of free disk space). A local copy will be available during the event.
* Clone Git Repo: https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA.wiki.git

# WebUI

General workflow: First, a BLAST query has to be submitted from our **TODO FIX LINK** [web interface]() (see [here](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/wiki/Getting-Started/webui)). Once the query is complete, a result file will be provided. This result file can be [loaded and explored with a Jupyter Notebook](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/wiki/Getting-Started/explore-the-distributed-blast-output). You can then [enhance it by adding metadata](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/wiki/Enhancing-the-Index).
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

# Explore the distributed BLAST output

The BLAST output file can be explored with the **TODO ADD URL** [provided Jupyter Notebook]().

To install and run Jupyter locally, see [here](https://jupyter.org/install):

```
pip install jupyter  # Install Jupyter
jupyter notebook     # Start the Notebook, in the same directory as the result files (or in a parent directory)
```

When your browser shows the notebook, click to open the `ipynb` file and follow the instructions.