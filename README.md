# bio-ml

## Dataset / Aim
The dataset consists of DNA segments (k-mers) shared by a subset of Neisseria gonorrhoeae strains that
are statistically associated with resistance to different antibiotics (Azithromycin, Cefixime,
Ciprofloxacin). Classifiers trained from these datasets will accelerate the assessment of potential
antibiotic-resistant strains in samples, providing guidance for ongoing medication therapy

### 1 antibiotic resistance file (resistance.csv)
• Colum 1: Sample_ID
• Colum 2-4: Whether or not the sample exhibits resistance to the antibiotic
### 3 k-mers files (e.g. kmers_azithromycin.csv)
• Colum 1: Sample_ID
• Column 2-*: Presence/absence (1/0) of the sequence

## Main Objective 
The goal is to develop the following pipeline for one of the antibiotics and then reuse it for the remaining
two and compare the performance of the models.

## Project 2 
Classify bacterial genomic amino acid  sequences into sporeformers or not sporeformers

## Dataset / Aim

cog_yes, cog_no, faa_yes, faa_no : eggNOG IDs for annotated aa sequences and raw aa sequences of 
100 known sporeformers and 100 known not-sporeformers

## comit info
Project2
Hello. Some month ago I bought a book: 
Muhammad Nabeel Asim
Sheraz Ahmed
Andreas DengelArtificial Intelligence for Motecular Biology. 

There are some chapters about amino acid sequence encodings which I tried to use in combination with some vibe coding experiments. The most important part was though based on the cog_yes and cog_no files - these contained eggNOG IDs which stand for annotated aa sequences (i.e. sequences for which a name and function have been successfully matched). 

This biological additional know-how that so to speak comes as a "built in" pre-pipeline before the feature generation where each unique eggNOG ID was made a column and the values of the data frames are simply presence or absence. 

The ML model trained on this dataset did best. I also did some further experiments using the faa_yes and faa_no files that contain the raw aa sequences - but these did not beat the model with the unique eggNOG IDs. 

Currently I am still working on a "custom build" where I try to use known sporulation sequences like sp0A and others known to be typical for endospores and exospore to build custom profile HMMs by scraping some data from NCBI form various spore formers. Maybe at a certain point this will enable als o some of the biological pre-pipeline knowledge if working on unknown raw aa sequences.                              
Feel free to join in.
