## The tools at our disposal

This section is an overview of the types of things we can do to the initial structure of our model to make them the way we want them to be and the tools we use to accomplish them.

* PyMOL: extract and delete pieces from our file, as well as combine two files into one.
* UCSF Chimera: mutate amino acid residues
* Autodock: twisting a ligand so it fits inside or near the protein
* Gedit: everything, or formatting

## Gedit, the ultimate tool

The structure of our model is stored in a specific file format (.pdb). In theory, we could edit the structure with a text editor and call it a day. But the geometric calculations required to add atoms into the structure may be enough to convince you to use some of the molecular tools above. Using the tools come at an expense though. Through many different ways, the tools cause you to lose focus of what you're really trying to do. Using them can also make the process seem disjointed and not make sense. Furthermore, they can act as a crutch.  

In the end what matters is not the tools that you are using but the file that you are creating. This file describes the structure of your model which you will need to run your simulation.

## PDB File format
Some programs will reformat the .pdb when you save them. The .pdb can become misformatted in other ways too. The file format is important and sometimes misformatting will cause errors in the programs you run. You will have to fix these formatting issues before continuing on to the next step. However other times they won't. Mindfulness about this potential pitfall will help you as you're building your model.

Learn more about the PDB file format, and specifically the ATOM and TER syntax, on the world-wide PDB website at <http://www.wwpdb.org/documentation/file-format>. 

## Conclusion
There are pages on this wiki for using PyMOL, UCSF Chimera and Autodock to help you build your model. 

Next, it's time to build some parameter files. Ylok.