## The tools at our disposal

This section is an overview of the types of things we can do to the initial structure of our model to make them the way we want them to be and the tools we use to accomplish them.

* PyMOL: extract and delete pieces from our file, as well as combine two files into one.
* Chimera: mutate amino acid residues
* Autodock: twisting a ligand so it fits inside or near the protein
* Gedit: everything, or formatting

## Gedit, the ultimate tool

The structure of our model is stored in a specific file format (.pdb). In theory, this file could be opened by most text editors, and, if we knew the [format](http://www.wwpdb.org/documentation/file-format), we could add or delete rows of information and create our structure. While deleting stuff isn't so bad, adding atoms can be a handful: you have to do your own geometric calculations to get the correct xyz coordinates of each atom you're adding. Using the tools might be quicker and more accurate. 

However, using the tools come at an expense. Through many different ways, the tools cause you to lose focus of what you're really trying to do. The result of this is wasting time. Using them can also make the process seem disjointed and not make sense. Furthermore, they can act as a crutch when they don't do what you need them to. Its important to remember that, in the end, what matters is not the tools that you are using, but rather the file that you are creating. This file describes the structure of your model which you will need to run your simulation.

Also, some programs (I'm looking at PyMOL here) will screw around with the formatting of the file. The file format is important, and you will have to fix formatting errors before continuing on to the next step in the molecular dynamic process. Learn more about the PDB file format, and specifically the ATOM and TER syntax, on the world-wide PDB website at <http://www.wwpdb.org/documentation/file-format>. 

**Note:** While important, I have found that the format of the .pdb can be loose for the purposes of Amber. For instance, I've noticed that the numbering on each atom doesn't need to be correct according to its position in the file for the next step in the process to work. 

## Some general comments about the structure of the .pdb
...

## Conclusion
There are pages on this wiki for the software tools mentioned above. 

Next, it's time to build some parameter files. Ylok.