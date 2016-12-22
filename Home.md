## mdmm-tutorials wiki
Welcome to the mdmm-tutorials wiki! 

This wiki will walk you through how to run molecular dynamics simulations for a protein using Amber 16. It will also introduce some molecular visualization techniques and Linux. Note that this wiki is currently under construction. Pages with strikethroughs (e.g. ~~Title of page~~) indicate what is still to come.

Thanks for viewing. Ylok.
***
## Overview
#### First, you need a computer.  
* Cluster specifications  
* Linux Introduction (CentOS, GNOME, bash)  
* Introduction to Amber 16

#### Starting from scratch: initial structure  
* How do I get a structure to build my model?
* ~~Visualize your molecule in PyMOL~~

#### Build the perfect 3D model: structure editing  
* How do I build the model the way I want it?
* PyMOL as a tool to extract and combine
* UCSF Chimera as a tool to mutate residues
* Autodock as a tool to fix molecules together

#### More than just a 3D representation: generating parameters  
* What are parameters?
* Amber tleap generates input files for a simulation  

#### Ready to go? Let's roll: running a simulation  
* How does molecular dynamics work?
* Amber pmemd.cuda runs a simulation
* Running five simulations for each model with Amber pmemd.cuda
* More comments while running Amber pmemd.cuda

#### Now what?  
* Visualize your simulation as a movie in VMD  
* Using python and the pytraj module to edit your simulation files
* Calculate and graph RMSD and RMSF in python using pytraj and matplotlib
