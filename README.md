# A Historical Database for the Study of Obstruent-Lateral Palatalization in Ibero-Romance

Code for the following paper:
  García-Covelo, Andrea. 2026. "A Historical Database for the Study of Obstruent-Lateral Palatalization in Ibero-Romance". Proceedings of LREC 2026 (in press). DOI: [to be added]

## Description
This repository contains the R code used to filter, count, and summarize the data reported in the paper. The script processes a historical corpus of obstruent-lateral clusters in Ibero-Romance and produces the token counts and breakdowns presented in the publication (Section 3).

# File contents
- lrec_2026_historical_database.Rmd: R Markdown script with the filtering and counting operations used to produce the numbers reported in the paper.

## Data
The corpus used is available on Zenodo:
  García-Covelo, Andrea. 2026. *Historico-etymological dataset on the development of obstruent-lateral clusters in Ibero-Romance* (Version 1.0) [Dataset]. 10.5281/zenodo.18818049
  
To run the code, download the dataset from Zenodo and place corpus_olclusters.csv in a data folder.

## Related repositories
- resource-digitalization: Python code for the digitalization, structuring or information extraction of several linguistic resources used in the construction of the corpus.

## Requirements
- R (tested version 4.4.1.)
- Packages: tidyverse, knitr

## Citation
If you use this code, please cite the paper:
  García-Covelo, Andrea. 2026. "A Historical Database for the Study of Obstruent-Lateral Palatalization in Ibero-Romance". Proceedings of LREC 2026 (in press). DOI: [to be added]

## License
This code is licensed under the MIT License.
