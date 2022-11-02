## This workflow covers downloading files from iCn3D. 

### The following files and scripts were used:

- download_icn3d_mutations_and_wt.py
    - Python script located in this repo
    - Requires selenium and geckodriver python packages
- s2648.csv
    - Dataset from https://protddg-bench.github.io/s2648/

### Preprocessing

First, the s2648.csv file has the entry for the PDB ID 2A01 removed as that ID is categorized as obsolete (https://www.rcsb.org/structure/removed/2a01). This can be done with the following command: 

`grep -v 2A01A,2A01,A,L141R,-0.65,7.40,25.00 s2648.csv > s2648_filtered.csv`

With download_icn3d_mutations_and_wt.py and s2648_filtered.csv in the same directory and a folder to save the files to, run 

`python download_icn3d_mutations_and_wt.py -i s2648_filtered.csv -o <folder> -v`

The `-v` argument is optional and provides a verbose output for the download progress of the files. 
