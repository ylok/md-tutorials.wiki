## Using `tleap` to generate the input files
#### Overview
`tleap` is a program included in Amber that we will use to generate the input files (.inpcrd and .prmtop) for the simulation. We will also use it to add water molecules to our simulation and neutralize any charge in the model. The first step is to write a script to do these things. Then we will execute our script in `tleap` to get our input files.

#### Write the script file
First we will write the script file.
```
Filename: tleap.in
----------------------
source leaprc.protein.ff14SB                         <- loads in parameter files as well as partial charges/topology libraries for stanadard protein residues             
source leaprc.gaff2                                  <- loads in parameter files for other residues (e.g. ligands)
source leaprc.water.tip3p                            <- loads in parameter files for water
loadamberparams frcmod.ionsjc_tip3p                  <- (not sure)

system = loadpdb ./protein.pdb                       <- loads in the .pdb of our model
solvatebox system TIP3PBOX 8                         <- Adds water (model: TIP3P) to our .pdb with a 8 Angstrom buffer on all sides
addIonsRand system Na+ 0                             <- Neutralizes any negative charge in the system with sodium ions
addIonsRand system Cl- 0                             <- Neutralizes any positive charge in the system with chloride ions

savepdb system ./amber.pdb                           <- Saves a .pdb of our model with solvent / ions
saveamberparm system ./amber.prmtop ./amber.inpcrd   <- Saves the input files of our model for the next step
```

#### Run `tleap`
Once the script has been created, run the following command in the bash shell:
```
$ tleap -s -f tleap.in
```
Make sure `tleap.in` and `protein.pdb` are in the current directory.

#### Missing parameters on the ligand

If the ligand is missing parameters you can use the Amber programs `antechamber` and/or `parmchk2` to generate them. For more information on `antechamber` and `parmchk2`, see sections 15 - 15.2 "Antechamber and GAFF" (pages 270-277) of the Amber 16 Reference Manual.  
<http://ambermd.org/doc12/Amber16.pdf>

## Conclusion and More Information
For more information on `tleap`, see section 13 "LEaP" (pages 199 - 233) of the reference manual.

Now you have the input files required to run a simulation. That's where we're heading next.

Thanks for reading. Ylok