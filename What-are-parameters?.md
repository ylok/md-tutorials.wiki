## What are parameters?

Parameters describe the forces each atom in a structure experience over the course of a simulation. Up to this point we've only talked about the initial starting coordinates of the protein. We will have to generate a parameter file for our protein (`.prmtop`) before we can run a simulation.

## What parameters are we going to use?

For our molecular dynamics simulations we are going to use the following force fields included in Amber 16:
* ff14SB, a force field for protein residues
* gaff2, a generalized force field for ligands  
* tip3p, a force field for a specific model of water molecules

The gaff2 force field may be missing parameters for your specific ligand. If this happens, you can use the Amber programs `antechamber` and/or `parmchk2` to generate them. More information in the section on `tleap`.

## More information

For more information on parameter files, read section 14.1 "Understanding Amber parameter files" (pages 234-242) in the Amber 16 Reference Manual. <http://ambermd.org/doc12/Amber16.pdf>

For more information about the ff14SB force field and Amber force fields in general, read the introduction to section 3 "Molecular mechanics force fields" (pages 33-34) and section 3.1.1 "The ff14SB force field" (pages 34-35) in the Amber 16 Reference Manual.

Note about partial charges from page 241 of the Amber 16 Reference Manual:
> For Amber force fields, partial charges do not appear in parameter files. For proteins and nucleic acid force fields that use fragment (residue) libraries, partial charges are pre-defined and have been computed from electrostatic-potential fitting of high-level _an initio_ QM. They are automatically assigned by tools like _tleap_


Thanks for viewing. -Ylok