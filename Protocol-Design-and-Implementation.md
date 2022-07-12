We are currently designing the protocol with GROMACS in mind. The overall workflow is to:

1. Retrieve the scap processed PDB file from iCn3D for the mutation. 
2. Check the file to see if there are any attributes in the file that requires a warning for the user, such as hetatms within a distance from the mutation. 
3. Run the MD simulation in GROMACS

Current goals:

(2) We have a script to check for hetatms and return 1 or 0 if they are within a residue. This file can be modified depending on how we want it to interface with iCn3D. 
(3) The current plan is to use a simulation without any solvent due to the running time constraints of a web application. 

