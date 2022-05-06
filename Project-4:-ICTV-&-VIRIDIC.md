**Week of 04-25-2022**
***

Jacob: work through getting run times and memory use from the blast, sort blast, and distance calculation python scripts; get run-time and memory use for python wrapper run2.py; add results to the presentation

Rhea: work through presentation - introduction, tools, and limitations

Sabrina: Add to presentation about the comparison to other tools slide

Sidra: work through getting run times and memory use from the fullfastadownload and accessions R scripts and for the modify_fasta python script ; add results to the presentation

**Checklist for completion by Monday 05-02-2022:**

Everyone has completed adding their parts to the presentation


***

**Week of 04-18-2022**
***

Jacob: work through parsing blast output and getting totident

Rhea: update about ncbi_datasets

Sabrina: update documentation about the intergenomic similarity distance calculation python script

Sidra: resolve rentrez request errors


**Checklist for completion by Monday 04-25-2022:**

Jacob: get totident calculation python script

Rhea: work through updating readme and try to modify fasta headers

Sabrina: look into writing code for the distance calculation in python

Sidra: have accession IDs for majority of species, write/finish code for modifying fasta headers in python


***


**Week of 04-11-2022**
***

Jacob: Run BLAST and sort output 

Rhea: ncbi_datasets code

Sabrina: Add code about the distance equation

Sidra: work through rentrez


**Checklist for completion by Monday 04-18-2022:**

Jacob: sort BLAST output

Rhea: ncbi_datasets and look into alternative solutions

Sabrina: look through documentation for distance equation

Sidra: run through rentrez, modifying headers, and getting accession IDs

***

**Week of 04-04-2022**
***

Sabrina: Update documentation about intergenomic similarity distance algorithm that is used by VIRIDIC. Add each link to BLAST Wiki Page with a description.

Jacob: Run BLAST with first 30 species FASTA seqs - these may not have the modified headers

Rhea: Check if can download FASTA seqs through this tool: https://github.com/ncbi/datasets 

Sidra: Write Rscript for retrieving FASTA seqs for first 30 species.

**Checklist for completion by Monday 04-11-2022:**

Sidra: Have the FASTA seqs for first 30 species - if does not work then modify Rscript or use the ncbi dataset tool

Rhea: Have tried or installed the ncbi dataset tool

Sabrina: update on how to implement the intergenomic similarity distance algorithm that is used by VIRIDIC

Jacob: BLAST test run with 30 species FASTA seqs - and next step to parse the BLAST output

***

**Week of 03-28-2022**
***

Jacob: Trial run of VIRIDIC with sample data

Sidra: Format sample data header as: ">NC_number NCBI Name | ICTV species name | ICTV genus name | ICTV family name" and update Google Slides

Rhea: Work on retrieving accession ids and fasta sequences

Sabrina: Write a python script that will use pandas to read the complete ICTV Master Species .xlsx file and write a new species only .txt or .csv file.

**Checklist for completion by Monday 04-04-2022:**

Everyone committed to Proj-4-ictv-viridic repository

Everyone worked on the Google Slides presentation

***

**Week of 03-21-2022**
***

Jacob: Completed installation of VIRIDIC and Singularity

Rhea: Completed R installation and required packages and dependencies

Sabrina: Downloading and parsing through the ICTV 2020 Master species list and running through the current code (03-21-2022) and becoming familiar with VIRIDIC, ICTV, and rentrez package

Sidra: Completed installation of required R packages and dependencies and installed RStudio Server (http://10.17.28.48:8787/) for the remote machine and updated code to retrieving fasta sequences and accession IDS (under update in 03-21-2022 code)

**Checklist for completion by Monday 03-28-2022:**

Jacob: Try to run 1 fasta file in VIRIDIC

Rhea: Continue retrieving sequences with the reutils package

Sabrina: If completed running the current code (03-21-2022) then can update the NCBI slide in Google Slides & upload a screenshot of what a fasta file looks like to the Google Slides and also try read in the csv file and save the third sheet as a new file using pandas in python - this will be saved as a python file and uploaded to GitHub.

Sidra: Update Google Slides presentation & retrieve sequences with reutils