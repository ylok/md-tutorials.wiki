## The tools at our disposal

This section is an overview of the types of things we can do to the initial structure of our model to make them the way we want them to be and the tools we use to accomplish them.

* PyMOL: extract and delete pieces from our file, as well as combine two files into one.
* UCSF Chimera: mutate amino acid residues
* Autodock: twisting a ligand so it fits inside or near the protein
* Gedit: everything, or formatting

## Gedit, the ultimate tool

The structure of our model is stored in a specific file format (.pdb). In theory, we could edit the structure with a text editor and call it a day. But the geometric calculations required to add atoms into the structure may be enough to convince you to use some of the molecular tools above.

Using the tools come at an expense though. Through many different ways, the tools cause you to lose focus of what you're really trying to do. Using them can also make the process seem disjointed and not make sense. Furthermore, they can act as a crutch. In the end what matters is not the tools that you are using but the file that you are creating. This file describes the structure of your model which you will need to run your simulation.

Also, some programs will reformat the file in a way that leads to errors further down the line. The file format is important, and you will have to fix formatting errors before continuing on to the next step in the molecular dynamic process. Learn more about the PDB file format, and specifically the ATOM and TER syntax, on the world-wide PDB website at <http://www.wwpdb.org/documentation/file-format>. 

**Note:** While important, I have found that the format of the .pdb can be loose for the purposes of Amber. For instance, I've noticed that the numbering on each atom doesn't need to be correct according to its position in the file for the next step in the process to work. 

## Some general comments about the structure of the .pdb
...

## Conclusion
There are pages on this wiki for using PyMOL, UCSF Chimera and Autodock to help you build your model. 

Next, it's time to build some parameter files. Ylok.