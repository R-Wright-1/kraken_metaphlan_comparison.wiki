# DATABASES

Note that this was taken from the [Dropbox README](https://www.dropbox.com/sh/lvlz2wpsssvsrad/AACQYzQmGc8hXl1R5rZrbz9Ra/databases?dl=0&preview=README.txt&subfolder_nav_tracking=1). 

This folder contains a folder for each database as well as md5 sum files for checking each database against. 

_Please note that to download many of these files from the command line (i.e. using wget), you will need to change the =0 at the end of the link to =1_

* The largest database is now hosted on AWS. You can see details on how to do that [here](https://github.com/R-Wright-1/kraken_metaphlan_comparison/wiki).

* All databases were built specifically for this project aside from the kraken2_minikraken2_v2_8GB_201904_UPDATE and the kraken2_standard_0521 (which were downloaded from https://ccb.jhu.edu/software/kraken2/index.shtml?t=downloads and https://benlangmead.github.io/aws-indexes/k2, respectively). 

* Each folder contains - at a minimum - the hash.k2d, opts.k2d and taxa.k2d files needed for running kraken as well as the .kmer_distrib files needed for running Bracken (at least with a read length of 150bp).  

* Note that for the larger databases the hash.k2d files had to be split into several smaller files for uploading to dropbox (kraken2_GTDBr202_RefSeqV205 ~1.1TB, kraken2_RefSeqV205_Complete ~1.1TB and kraken2_RefSeqV205_Complete_500GB ~500GB) - the files in the hash_split folder within these database folders can just be combined with the cat command like so: cat hash_split/* > hash.k2d. There are md5 files for both the split hash files and the full hash files for these databases. 

* The kraken2_chocophlanV30-201901, kraken_GTDBr202_RefSeqV205 and kraken2_RefSeqV205_Complete databases contain lists of all of the genomes that were used to build them (the kraken2_RefSeqV205_Complete list was also used to build the _100GB and _500GB versions of this database).

* The kraken2_GTDBr202_RefSeqV205 database also contains a file that shows the taxonomy structure (db_samples.tsv) because THIS DATABASE DOES NOT USE NCBI TAXONOMY ID's. This is because many of the genomes in GTDB have been given a seven rank taxonomic classification that doesn't exist in the NCBI database where, for example, a genome is classified only to the strain and then the class rank in the NCBI database, but in the GTDB database it has been given a classification at each rank. These ID's also follow a tree structure, but if you try to search the NCBI database with them then you will get some odd results. There is a Python dictionary (gtdb_to_ncbi_taxid_all_levels.dict) in this folder (can be opened with e.g. pickle) that converts all levels of the GTDB taxonomic structure to the closest NCBI equivalent, if this is needed. The scripts used to generate this can be found on Github. 

* For the kraken2_RefSeqV208_nt (non redundant nucleotide database), I wasn't able to find details of all genomes that were included so this is just built directly from the single fasta file that was available for download at that time.

* Please get in touch with robyn.wright@dal.ca with any questions. 

* I can also provide any of the intermediate files used for database construction (for example, if you want to build bracken files for different read lengths). 