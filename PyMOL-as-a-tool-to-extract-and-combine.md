## Manipulating and extracting objects
#### Select
After loading your protein into PyMOL, click on an object in the display screen to select that object. Alternatively, you can click on the objects in the sequence display, if it is turned on. You can click on multiple residues, and your selection will be stored with the name '(sele)'.

The sequence display has the primary structure of the protein. It also has the "hierarchy of containers" that make up your object in PyMOL. This hierarchy can be used on PyMOL's command line can be used with the `select` command e.g.
```
PyMOL>select /3tbg//A                    <- Selects all the residues in chain A of the object 3tbg. This is an example of PyMOL's "hierarchy of containers".
```
More feats can be done with the `select` command, such as:
```
PyMOL>select within5, obj01 around 5     <- Selects all the atoms in other objects that are within five angstroms of obj01 and stores it with the name 'within5'
PyMOL>select within5, byres within5      <- Expands the selection 'within5' to include all the residues within the selection and overwrites 'within5'
```
Note that `select...around...` will only select atoms in _other objects_. Extract (or copy) a specific residue first if you want to find nearby atoms in the same object as the specific residue.

#### Extract, delete
Each selection can be turned into a new object. Alternatively, you can duplicate, rename, or delete objects by using the 'A' menu-bar next to the corresponding object.
```
(sele)  A -> copy to object 
(sele)  A -> extract object 
obj01   A -> duplicate object 
obj01   A -> rename object 
obj01   A -> delete 
all     A -> delete selections 
all     A -> delete everything  
```
The difference between copying and extracting is that extracting deletes the selected residues from their original object(s), while copying does not.

#### Examples
These functions allow you to extract one chain from a crystal structure to be the basis of your model and save it as a .pdb. They can also be combined to give you incredible insight into your system. For example, say you are studying a protein with a ligand bound in the active site and want to know what residues are within 10 angstroms of it. Begin by selecting the ligand and copying it to its own object. Then use `select xyz, ligand around 10` and `select xyz, byres xyz` to get all the residues in the protein that are within 10 angstroms of the ligand. Copy the selection to a new object and color this object black so you can recognize it from the other amino acids. 

Again, note that we have to first copy the ligand to its own object in order to find residues in _other objects_ i.e. the original protein, that are nearby.

## Saving (and combining) files

In the window with the menu-bar, if you click on _File_ you will have a number of options by which to save your work. You can save everything in PyMOL and return to it later (_File -> Save Session As..._), only a specific object (_File -> Save Molecule..._), or an image of your display window (_File -> Save Image As_). 

_File -> Save Molecule..._ also has some unique abilities. If you hold 'Ctrl' and click on more than one object, you can save all objects to a single .pdb. If you want the FASTA sequence of your protein, save your protein with the .fasta extension. This task can also be accomplished in the command line:
```
PYMOL> save 3tbg.fasta, 3tbg
```

## Conclusion and more information
For a more comprehensive guide on how to use selection commands in PyMOL, see: 
<http://pymol.sourceforge.net/newman/user/S0220commands.html>

For more information on PyMOL in general, check out the other PyMOL guide on this wiki.

Thanks for reading. Ylok.