## Getting Started
#### Opening PyMOL
You can open the application by clicking on the icon or via the terminal.
```
$ pymol             <- opens a pymol session
$ pymol file.pdb    <- opens a pymol session with file.pdb already loaded 
```
PyMOL opens with two windows: one with a menu-bar and one where eventually objects will be displayed. On the bottom of each is a command line interface `PyMOL>` where, like the terminal, you can interact directly with PyMOL instead of using the GUI.

#### Opening a file and viewing the file in PyMOL

In the window with the menu-bar, go to _File -> Open_ and click on the file you would like to open (e.g. file.pdb). Alternatively, you can download a file from the Protein Data Bank website <http://www.rcsb.org/pdb/home/home.do> from the PyMOL command line. 
```
PyMOL>fetch 3QM4     <- downloads 3QM4 crystal structure from the PDB website
```

After opening, use your mouse to change the view...
* left-click rotates around
* right-click zooms in or out 
* scroll-wheel changes the cutting depth 
* wheel-click translates the screen

#### Using ASHLC and other buttons

The object should appear in the right-hand panel in the display window. Click on the object's name or one of the five letters (A, S, H, L, or C) to modify how the object is displayed. For example, _A -> preset -> pretty_ will create an eye-pleasing image of your protein, the objects we'll be studying. Also, at the very bottom of this panel are some movie buttons (more on these in another guide) and other buttons that allow you to toggle the sequence display, a showcase view, and full-screen.

#### More commands
* _Display -> Background -> White_ - change the background of PyMOL to white  
* _Display -> Sequence_  - toggle the sequence display 
* _Wizard -> Measurement_ - measure the distance between two atoms. Click on two atoms to get the measurement object. Click "Done" to exit the wizard.  

```
PyMOL>set cartoon_transparency, 0.3, obj1    <- Sets the transparency of 'obj01' to 0.3. The range is from 0.0 to 1.0
PyMOL>set cartoon_transparency, 0.3          <- Sets the transparency of all the objects in PyMOL to 0.3. The range is from 0.0 to 1.0
```

## Conclusion and more information
If you are a student or teacher, you can down a free Educational-Use-Only PyMOL build [here](http://pymol.org/edu/?q=educational/). Otherwise you can find more information at <http://pymol.org/>. 

For a more extensive and thorough tutorial of PyMOL, check out <http://pymol.sourceforge.net/newman/user/toc.html>. You can jump to the section about the command line [here](http://pymol.sourceforge.net/newman/user/S0210start_cmds.html).

For a list of possible PyMOL commands, check out <http://pymol.org/pymol-command-ref.html>. The PyMOL command line also runs python commands and scripts, and you can use the up-and-down arrows to view previous commands.

You can also check out the <https://pymolwiki.org/> for more information

Learn more about calling PyMOL from the terminal here: <https://pymolwiki.org/index.php/Command_Line_Options>.

Thanks for reading. -Ylok.
