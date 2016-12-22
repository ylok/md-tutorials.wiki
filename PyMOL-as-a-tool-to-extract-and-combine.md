## Manipulating objects in PyMOL
#### Select
After loading your protein into PyMOL, click on an object in the display screen to select the specific residue of the object you clicked on. This residue can either be an amino acid or other molecule. You can also select individual residues by clicking on the residues in the sequence display. The sequence display, at the top of the display window, has the primary structure of the protein. It also has the hierarchy of containers in PyMOL that make up your object. You can click on multiple residues, and your selection will be stored with the name '(sele)'.

The command-line can be helpful here too. Some examples:
```
PyMOL>select /3tbg//A
PyMOL>select within5, obj01 around 5
PyMOL>select within5, byres within5
```
The first command makes use of the hierarchy of containers to select all the residues in chain A of the crystal structure 3tbg. The second command selects all the atoms in other objects that are within five angstroms of obj01 and stores it with the name 'within5'. To get all the atoms in all the residues within five angstroms, we use the third command to expand the original 'within5' selection. We will overwrite 'within5', although we could have chosen another name. For a more comprehensive guide on how to use selection commands in PyMOL, see: 
<http://pymol.sourceforge.net/newman/user/S0220commands.html>

#### Extract or Delete
Each selection can be turned into a new object. Alternatively, you can duplicate, rename, or delete objects.
* '(sele)' _A -> copy to object_ 
* '(sele)' _A -> extract object_ 
* 'obj01' _A -> duplicate object_ 
* 'obj01' _A -> rename object_ 
* 'obj01' _A -> delete_ 
* 'all' _A -> delete selections_ 
* 'all' _A -> delete everything_ 

**Note:** The difference between copying and extracting is that extracting deletes the selected residues from their original object(s), while copying does not.

#### Example
These functions can be combined to give you incredible insight to your system with a few simple commands. For instance, say you are studying a protein with a ligand bound in the active site and want to know what residues are within 10 angstroms of it. Begin by selecting the ligand and copy it to its own object (note that we have to first copy the ligand to its own object in order to find residues in _other objects_ i.e. the original protein, that are nearby.) Then use `select xyz, ligand around 10` and `select xyz, byres xyz` to get all the residues in the protein that are within 10 angstroms of the ligand. Copy the selection to a new object and color this object black so you can recognize it from the other amino acids. 

## Saving (and combining) files

In the window with the menu-bar, if you click on _File_ you will have a number of options by which to save your work. You can save everything in PyMOL and return to it later (_File -> Save Session As..._), only a specific object (_File -> Save Molecule..._), or an image of your display window (_File -> Save Image As_). 

_File -> Save Molecule..._ also has some unique abilities. If you hold 'Ctrl' and click on more than one object, you can save all objects to a single .pdb. If you want the FASTA sequence of your protein, save your protein with the .fasta extension. This task can also be accomplished in the command-line: `PYMOL> save 3tbg.fasta, 3tbg`

## Conclusion and more information


Thanks for reading. Ylok.