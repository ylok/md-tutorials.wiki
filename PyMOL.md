## Getting Started

#### Downloading & Opening PyMOL
If you are a student or teacher, you can down a free Educational-Use-Only PyMOL build [here](http://pymol.org/edu/?q=educational/). Otherwise you can purchase a subscription at <http://pymol.org/>. 

Once downloaded and installed, open the application by clicking on the icon. Alternatively, you can access the application via terminal. Learn more about using PyMOL in the terminal at this wiki: <https://pymolwiki.org/index.php/Command_Line_Options>. PyMOL opens with two windows: one with a menu-bar and one where eventually objects will be displayed. On the bottom of each is a command line interface `PyMOL>` where, like the terminal, you can interact directly with PyMOL instead of using the GUI.

#### Opening a file and display controls

In the window with the menu-bar, go to _File -> Open_ and click on the file you would like to open (e.g. file.pdb). Alternatively, if your file is on the Protein DataBank (PDB), you can use the command line to download files from their website:
```
PyMOL>fetch 3QM4 
```
After opening, use your mouse to change the view...
* left-click rotates around
* right-click zooms in or out 
* scroll-wheel changes the cutting depth 
* wheel-click translates the screen

The object should appear in the right-hand panel in the display window. Click on the object's name or one of the five letters (A, S, H, L, or C) to modify how the object is displayed. For example, _A -> preset -> pretty_ will create an eye-pleasing image of your protein, the objects we'll be studying. Also, at the very bottom of this panel are some movie buttons (more on these in another guide) and other buttons that allow you to toggle the sequence display, a showcase view, and full-screen.

#### More controls
* _Display -> Background -> White_ - change the background of PyMOL to white  
* _Display -> Sequence_  - toggle the sequence display 
* _Wizard -> Measurement_ - measure the distance between two atoms. Click on two atoms to get the measurement object. Click "Done" to exit the wizard.  

Also, on the command line:

    PyMOL>set cartoon_transparency, 0.3, obj1  
    PyMOL>set cartoon_transparency, 0.3

These commands allow you to set the transparency of a single object or all the objects in the PyMOL session. Range: 0.0 to 1.0

## Select, extract, delete
#### Select
Clicking on an object in the display screen will select the specific residue of the object you clicked on. In a protein, this means you can individually select the amino acids of the protein. You can also select individual residues by clicking on the residues in the sequence display. The sequence display, at the top of the display window, has the primary structure of the protein. It also has the hierarchy of containers in PyMOL that make up your object. You can click on multiple residues, and your selection will be stored with the name '(sele)'.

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

## Saving files

In the window with the menu-bar, if you click on _File_ you will have a number of options by which to save your work. You can save everything in PyMOL and return to it later (_File -> Save Session As..._), only a specific object (_File -> Save Molecule..._), or an image of your display window (_File -> Save Image As_). 

_File -> Save Molecule..._ also has some unique abilities. If you click on more than one object, you can save all objects to a single .pdb (in the case of a protein). If you want the FASTA sequence of your protein, save your protein with the .fasta extension. This task can also be accomplished in the command-line: `PYMOL> save 3tbg.fasta, 3tbg`

## Conclusion and more information
For a more extensive and thorough tutorial of PyMOL, check out <http://pymol.sourceforge.net/newman/user/toc.html>. You can jump to the section about the command line [here](http://pymol.sourceforge.net/newman/user/S0210start_cmds.html). For a list of the possible commands, check out <http://pymol.org/pymol-command-ref.html>. You can also check out the <https://pymolwiki.org/> or search online via Google, etc... for more information. The PyMOL command line also runs python commands and scripts, and you can use the up-and-down arrows to view previous commands.

Thanks for reading. Ylok.