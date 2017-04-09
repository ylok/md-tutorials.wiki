## Getting Started

#### Opening the simulation in VMD
Open the bash-shell in the same directory as your trajectory file (.nc) and its associated parameter file (.prmtop). Then run the following command:
```
$ vmd file.prmtop       <- Opens VMD with file.prmtop already loaded into VMD Main screen
```
Now, in the menu bar click _File -> Load Data into Molecule_. Browse for your trajectory (.nc) and specify **NetCDF (AMBER, MMKT)** as the file format. Note that you can also load in coordinate files such as .inpcrd or .rst, with the **AMBER 7 Restart** format.

Each frame of the simulation will load into VMD one after the other. You can speed up the process by hiding the image of the model on screen while it's loading. In the menu bar go to _Graphics -> Representations..._ then double-click on the line that says `all`. Now the line should be red indicating that it's hidden from the screen.

#### Interacting with the simulation

By default, left-clicking or right-clicking and moving the mouse will rotate the image. Use the scroll button to zoom in or out. If you press 'T' on the keyboard, right-clicking will translate the image on the screen. Press 'C' and right-clicking on an atom will change the center of rotation. Information about the selected atom will also be displayed in the bash shell. Press 'R' on the keyboard to rotate the image with your mouse again.

On the VMD Main window, the movie buttons and movie track can be used play through the simulation, specify which frame you want to move, etc... Below you can also change the speed of or the number of frames skipped through the simulation.

## Graphics Representations and Colors
#### Representations
Open the Graphic Representations window in the menu bar like above (_Graphics -> Representations..._). When you first open this up, there should be a smaller window inside with a single line that says `all`. This line identifies a given graphical representation of your model. You can add or delete representations using the 'Create Rep' or 'Delete Rep' buttons. Also by single-clicking on a line you can select that representation; double-clicking hides it from view.

When you select a representation, you have the ability to edit it with the options below the smaller window. 

#### Edit your representation
```
Field: Selected atoms
----------------------       
all                          -> Displays all atoms in the trajectory
protein                      -> Displays all atoms in the protein
resname ALA                  -> Displays all alanines
resid 40                     -> Displays residue 40
resid 100 to 110             -> Displays residues 100 to 110
resid 37 49 100 to 230 241   -> Displays the above commands can be combined like shown
resid 40 or resname CYS      -> Displays residue 40 and heme molecules
resid 67 and noh             -> Displays residue 67 with no hydrogen atoms
noh same residue as protein within 5 of resname HEM  -> Displays all residues in the protein that are within five angstroms of heme molecules.
```
```
Field: Draw Style -> Coloring Method
-------------------------------------
Name        -> Colors the selection by atom type
ResID       -> Colors the selection by residue name
ColorID     -> Colors the selection in a chosen color, creating a new field for you to choose the color
```
```
Field: Draw Style -> Drawing Method
-------------------------------------
Lines         -> Draws the selection as lines
Points        -> Draws the selection as points (bonds are not shown)
Licorice      -> Draws the selection with thick lines
New Cartoon   -> Draws the selection as a ribbon structure
```
```
Field: Trajectory -> Draw multiple frames
-------------------------------------------
now          -> For the given selection, shows only the current frames
1:100        -> For the given selection, overlaps frames 1 to 100 on top of one another
1:100:1500   -> For the given selection, overlaps every 100th frame between frames 1 and 1500
```
Note that residue numbering in VMD may differ from the numbering in the original protein sequence

#### Change the background color to white

In the menu-bar of the VMD Main Window, go to _Graphics -> Colors..._. Set the category to 'Display', the name to 'Background', and the color to '8 white' to make the background color white.

## Conclusion and More Information

For more information on VMD, see <http://www.ks.uiuc.edu/Research/vmd/> . Also, check out this introductory tutorial on PubMed Central <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2972669/> . There is a section in this tutorial about making movie files in VMD. 

An MD movie: <https://www.youtube.com/watch?v=NBfEJDQrKrA>