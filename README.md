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