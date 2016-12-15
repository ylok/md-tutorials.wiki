## Getting Started

#### Downloading PyMOL
If you are a student or teacher, you can down a free Educational-Use-Only PyMOL build [here](http://pymol.org/edu/?q=educational/). Otherwise you can purchase a subscription at <http://pymol.org/>. 

#### Opening PyMOL
Once downloaded and installed, open the application by clicking on the icon. Alternatively, you can access the application via terminal. Learn more about using PyMOL in the terminal at this wiki: <https://pymolwiki.org/index.php/Command_Line_Options>
    
Along the top is a panel with different menu-buttons. At the bottom of this panel is a command-line interface (begins with PyMOL>) Below this is the screen where molecules will be displayed. On the right-hand side of the display screen is a list of the objects currently on the screen. On the bottom of this panel too is the command-line interface and on the far-right some movie-like buttons.

#### Opening a file and display controls

In the menu-panel, go to *File -> Open* and click on the file you would like to open (e.g. file.pdb). Alternatively, if your file is on the Protein DataBank (PDB), you can use the command line to download files from their website:

    PyMOL>fetch 3QM4  

After opening, use your mouse to change the view...
* left-click rotates around
* right-click zooms in or out 
* scroll-wheel changes the cutting depth 
* wheel-click translates the screen

#### Right-hand panel display options

Each object on the right-hand panel has the the following buttons that when you click on them give you a menu that you can navigate through. In general, ...
* A has many different options. *A -> preset -> pretty* is a useful one, turning the object into an eye-pleasing image.
* S shows the object in a given representation (line, stick, ribbon, ...)
* H hides different representations of the object
* L adds or remove labels
* C changes the color scheme 
* Clicking on an object's name hides/unhides the object

On the bottom of this panel, there are...
* Movie buttons (more on these later)
* S toggles the display the object hierarchy for a given object (more on this later). If your object is a protein, it will also display the amino-acid sequence.
* Down arrow toggles the image to the left and right slightly
* F toggles PyMOL in or not in full screen

#### More controls
* _Display -> Background -> White_ changes the background of PyMOL to white  
* _Display -> Sequence_  toggles the display the object hierarchy and/or amino-acid sequence for a given object  
* _Wizard -> Measurement_ measures the distance between two atoms. Click on two atoms to get the measurement object. Click "Done" to exit the wizard.  

Also, on the command line:

    PyMOL>set cartoon_transparency, 0.3, obj1  
    PyMOL>set cartoon_transparency, 0.3

These commands allow you to set the transparency of a single object or all the objects in the PyMOL session. Range: 0.0 to 1.0

## Select, extract, delete

Clicking on an object in the display screen will select the specific residue of the object you clicked on. In a protein, this means you can individually select the amino acids of the protein. You can also select individual residues by clicking on the residues in the amino-acid sequence if displayed (see previous section). Clicking on multiple residues will increase your selection. Your selection will be stored with the name '(sele)'.

The command-line can be helpful here too. Some things you can do are select all the residues in a specific chain, select all atoms in other objects that are within five angstroms of one object, or expand the selection to include residues:

    PyMOL>select /3tbg//A
    PyMOL>select within5, obj01 around 5
    PyMOL>select within5, byres within5

**Note:** The second selection will be stored with the name 'within5'. The third selection 'within5' will overwrite the second selection. For a more comprehensive guide on how to use selection commands in PyMOL, see: 
<http://pymol.sourceforge.net/newman/user/S0220commands.html>

Each selection can be turned into a new object. Alternatively, you can duplicate, rename, or delete objects.
* '(sele)' _A -> copy to object_ creates a new object from your selection
* '(sele)' _A -> extract object_ creates a new object from your selection, deleting the selected residues from the other objects.
* 'obj01' _A -> duplicate object_ creates a duplicate of an object
* 'obj01' _A -> rename object_ allows you to rename the object
* 'obj01' _A -> delete_ deletes the object from PyMOL
* 'all' _A -> delete selections_ deletes all the selections in PyMOL
* 'all' _A -> delete everything_ deletes everything in PyMOL

These functions can be combined to give you incredible insight to your system with a few simple commands. For instance, say you are studying a protein with a ligand bound in the active site and want to know what residues are within 10 angstroms of it. First, select the ligand and copy it to its own object. Then use the select 'around' and 'byres' commands to get all the residues within 10 angstroms of it from other objects. Copy the selection to a new object and color this object black so you can recognize it from the other amino acids. 

## Saving files

(more to come)

## Autodock notes

(more to come)

## "Copy-and-paste" modeling

(more to come)

## Conclusion and more information
For a more extensive and thorough tutorial of PyMOL, check out <http://pymol.sourceforge.net/newman/user/toc.html>.  

You can use the up-and-down arrows to view previous commands in the PyMOL command interface.
