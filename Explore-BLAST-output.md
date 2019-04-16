The BLAST output file can be explored with the provided [Jupyter Notebook](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/blob/master/jupyter_notebook/explore_blast_output.ipynb) (further instructions and details are in the notebook.)

**Computation results on the [test datasets](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/tree/master/data) are located [in the repository](https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/blob/master/data/results.gz).**

## Reproducing

Command line parameters `-dbsize 9762039423 -outfmt 6 -perc_identity 90 -evalue 1e-125` were used when executing `blastn`.
* `-dbsize 9762039423` is the size of the input database. It was used to provide the distributed computing service with data required to compute e-values.
* `-outfmt 6` sets BLAST output format to tab-separated columns.
* `-perc_identity 90` requires the matches to have at least 90% identity to minimize inaccurate matches.
* `-evalue 1e-125` further minimizes inaccurate matches.

*Note: approximately 2600 CPU-hours were used to produce the computation results.*