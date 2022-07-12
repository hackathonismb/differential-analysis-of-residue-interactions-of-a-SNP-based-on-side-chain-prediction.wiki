We are currently designing the protocol with GROMACS in mind. The overall workflow is to:

1. Retrieve the scap processed PDB file from iCn3D for the mutation. 
2. Check the file to see if there are any attributes in the file that requires a warning for the user, such as hetatms within a distance from the mutation. 
3. Run the MD simulation in GROMACS

Current goals:

- (2) We have a script to check for hetatms (non-standard residues) and return 1 or 0 if they are within a residue. This file can be modified depending on how we want it to interface with iCn3D. 
    - Immediate TODO: 
        1. processing for removing water and hetatms (separate script)
        2. report closest distance to the mutation, csv output
        3. Parse the mutation chain and residue information from the file itself
- (3) The current plan is to use a 2-step process where a user can retrieve either result:
    1. Backbone energy minimization
    2. MD simulation
- (3) We plan on implementing gmx_MMPBSA as part of the pipeline, which performs end-state energy calculations. 



