### Introduction

This analysis uses EMBER3D to generate PDB files from sequence representations of the WT and mutation data downloaded from iCn3D. The PDB files generated for mutants are compared to other methods of estimating the effects of single point mutations. 

### Files and Scripts

**This Repo**
- pdb_analysis_library.py
- pdbs_to_fastas.py
- correct_ember_files.py

**Files previously generated**
- WT and Mutation files downloaded from iCn3D

**External Programs**
- EMBER3D
    - Download and installation instructions here: https://github.com/kWeissenow/EMBER3D

### Converting PDB files to FASTA format

EMBER3D takes in FASTA files representing the protein AA sequence and outputs PDB structures. To utilize it we first take the PDB files downloaded from iCn3D and convert them to FASTA format. Given an input folder that contains the downloaded PDB files and an output folder to save the new FASTA files to, run the following command:

`python pdbs_to_fastas.py -i <input_folder> -o <output_folder> -v`

The `-v` argument for verbose output is optional and provides information on files that cannot be converted. When we ran this, a small set of PDB IDs could not be converted: [5CRO, 2HPR, 1MBG, 1ONC, 3PGK, 1AM7].

For 5CRO, the mutations reference a chain A that is not present on the iCn3D download. For the rest, they include PTM/non-standard amino-acids and are thus skipped. 

### Running EMBER3D

After installing EMBER3D, the predict.py script was used across all FASTA files. For our implementation, we had an input folder, "Fasta_Benchmark" with all of the FASTA files and an output folder, "EMBER3D_OUT" to save the results and ran the following command:

`for i in $(find FASTA_Benchmark/*.fasta); do python predict.py -i $i -o EMBER3D_OUT --no-distance-maps; done`

### Correcting residue numbers

The residue number for the EMBER3D PDB output begins at 1 while the original PDB files typically do not. Using the folder with the ember3d files <ember_folder>, a folder with the original WT PDB files <wt_folder> and a folder to save the output <output_folder>, the following command was run:

`python correct_ember_files.py <ember_folder> <wt_folder> <output_folder>`




