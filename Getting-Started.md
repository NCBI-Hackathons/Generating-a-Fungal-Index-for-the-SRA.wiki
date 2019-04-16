# Agenda
1. Introduction
1. Set up
1. Walkthrough / Demo
    1. Searching the SRA
    1. Exploring Results
    1. Enhancing the Search Index
1. Discuss goals for the day
1. _Make stuff_

# Getting Set up

There are a few things you'll want to set up on your machine to get started:
* [Python](https://www.python.org/downloads/) (3.3 or greater; ideally 3.6 or greater) (you can manage different versions of Python easily with [pyenv](https://github.com/pyenv/pyenv/))
* Install [Jupyter Notebook](https://jupyter.org/install)
* Download metadata resources:
  * [SRAdb](https://s3.amazonaws.com/starbuck1/sradb/SRAmetadb.sqlite.gz) (SQLite3 - 2.5GB compressed, 40GB uncompressed)
  * [BioSample](https://www.ncbi.nlm.nih.gov/public/) (xml - 790MB download)
* Clone this Git repository : `git clone git@github.com:NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA.git`
  * _Note:_ The repository contains files larger than the github imposed limit (100MB). In order to clone the repository you need to install [git-lfs](https://git-lfs.github.com/).