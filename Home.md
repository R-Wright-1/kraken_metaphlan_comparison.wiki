Welcome to the kraken_metaphlan_comparison wiki!

## This repository contains information on all analyses carried out for Wright, Comeau and Langille (2023) [**From defaults to databases: parameter and database choice dramatically impact the performance of metagenomic taxonomic classification tools**](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000949)

## **Please note that if you are here because the Dropbox link to download the databases doesn't work, you can download the databases from [OSF here](https://doi.org/10.17605/OSF.IO/2XVTN)**

Some of this will probably change over time with updates to the databases etc, but the version that was current at the time the paper was accepted for publication is the 2022-09 (September 19th 2022) archive. 

Please get in touch with [Robyn Wright](mailto:robyn.wright@dal.ca) with any questions.

There are R markdown documents describing all of the analyses run in [r_markdown](https://github.com/R-Wright-1/kraken_metaphlan_comparison/tree/main/r_markdown). Following the numbered .Rmd documents in order will run through all database building, classification of samples, processing and analysis of classifications and figure generation. There are all also available as HTML documents [here](https://doi.org/10.17605/OSF.IO/2XVTN) (in the R_code_markdown folder). You can also find scripts and instructions for comparing a new database with our best-performing database (NCBI RefSeq Complete V205).

All databases that we used and created as well as samples used and intermediate files created during the analysis can be downloaded through [OSF](https://doi.org/10.17605/OSF.IO/2XVTN). Please follow the README files within these folders for more details on these files. (Note that the files are also on Dropbox, but Dropbox keeps temporarily blocking the links for exceeding their bandwidth limits). 

We have created an [Amazon Machine Image (AMI)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) (ID: ami-04ae7dc734c4934ec). We are currently working on a [tutorial for using this](https://github.com/R-Wright-1/kraken_metaphlan_comparison/wiki/Using-an-Amazon-Machine-Image-for-analysing-samples-with-Kraken2) with the largest database (i.e., the database that we found to perform the best) and running this with your own samples. Note that there will be a cost associated with this (for the computing time used through AWS - payable directly to them, and not to us), but we will aim to provide a rough guide as to how much this is expected to be.
