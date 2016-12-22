## Getting started 
#### Opening the python interpreter 

To open the python interpreter, open a bash-shell and run the following command:
```
$ python     <- opens python interpetor
```
Instead of using bash commands in this shell, you can now use python commands. To exit the interpreter and return back to the bash shell, use the `quit()` command.

#### Importing pytraj
Once inside the python interpreter, you can import the pytraj module into your session using the following command:
```
>>> import pytraj as pt     <- imports pytraj into the interpreter with name 'pt'
```
All items inside the pytraj module can now be accessed with the shortened 'pt' and the following syntax:
```
>>> pt.function()     <- use a generic function() in pytraj
```

## Pytraj examples
#### Shortening a simulation file
This snippet of code cuts the first 1000 frames from a simulation and saves the result.
```
>>> sim = pt.iterload("file.nc",top="file.prmtop")   <- Loads in our simulation ('sim')
>>> sim                                              <- Displays some information about 'sim'
>>> subset = sim[1000:]                              <- Takes every frame after the first 1000 from 'sim' and saves the result as 'subset'. This code is an example of python list-splicing notation
>>> sim.n_frames                                     <- Displays the number of frames in 'sim'
>>> subset.n_frames                                  <- Displays the number of frames in 'subset'
>>> subset.save(filename="edited.nc")                <- Saves 'subset' 
```
#### Removing solvent molecules from a simulation file
This code cuts all the solvent molecules (water, sodium and chloride ions) from a simulation and saves the result.
```
>>> sim = pt.iterload("file.nc",top="file.prmtop")   <- Loads in our simulation ('sim')
>>> sim                                              <- Displays some information about 'sim'
>>> nosolvent = sim['!:WAT,Na+,Cl-']                 <- Removes water, sodium and chloride ion residues from 'sim' and assigns result to 'nosolvent'. This code is an example of Amber masks. 
>>> sim.topology.n_residues                          <- Displays the number of residues in 'sim' 
>>> nosolvent.topology.n_residues                    <- Displays the number of residues in 'nosolvent' 
>>> sim[0].n_atoms                                   <- Displays the number of atoms in the first frame of 'sim' 
>>> nosolvent[0].n_atoms                             <- Displays the number of atoms in the first frame of 'nosolvent' 
>>> nosolvent.save(filename="edited.nc")             <- Saves 'nosolvent' 
```
#### Sampling a simulation file and superpositioning the frames according to backbone atoms
Here every 25th frame from a simulation is taken and the images are superpositioned on top of one another according to their backbone atoms (alpha carbons, carbonyl carbons, and nitrogens). The resulting simulation is saved.
```
>>> sim = pt.iterload("file.nc",top="file.prmtop")   <- Loads in our simulation ('sim')
>>> sim                                              <- Displays some information about 'sim'
>>> subset = sim[0:-1:25]                            <- Takes every 25th frame from 'sim' and saves the result as 'subset'. This code is another example of python list-splicing notation
>>> subset = subset.superpose(mask="@CA,C,N")        <- Superpositions the frames in 'subset' to the first frame (default) according to alphac-carbons, carbonyl carbons, and nitrogens. This code is another example of Amber masks. 
>>> subset.save(filename="edited.nc")                <- Saves 'subset' 
```

#### Removing solvent molecules from the parameter files
This code removes solvent molecules (water, sodium and chloride ions) from a paremeter file
```
>>> top = pt.io.load_topology("file.prmtop")         <- Loads in our parameter file ('top')
>>> top                                              <- Displays some information about 'top'
>>> top = pt.strip(top,":WAT,Na+,Cl-")               <- Removes water, sodium and chloride ion residues from 'top'
>>> pt.io.save("vmd.prmtop",top,overwrite=True)      <- Saves 'top', overwriting any existing files with the same filename. 
```
Modifying parameter files is necessary to view simulations in VMD when the number of atoms in a simulation has been modified after the creation of the original parameter file. This can be the case when the `ntwprt` tag is used in a configuration file for pmemd.cuda, or when atoms and residues have been stripped from the simulation using pytraj like in the examples above.

#### RMSD, RMSF, and graphing them in matplotlib
With pytraj we can rather easily calculate certain statistics about our simulation such as the root-mean-square deviation (RMSD) of the backbone atoms of our simulation over time or the root-mean-square fluctuation (RMSF) of the backbone atoms in our simulation.
```
>>> ...
>>> rmsd_values=pt.rmsd(sim,mask="@CA,C,N")    <- Calculates RMSD values of backbone atoms in 'sim'
>>> rmsf_values=pt.rmsf(sim,mask="@CA,C,N")    <- Calculates RMSF values of backbone atoms in 'sim'
>>> ...
```
We can then use the matplotlib module (included in the Anaconda distribution of Python 2.7), and specifically pyplot, to graph our results. See <http://amber-md.github.io/pytraj/latest/tutorials/rmsf.html> for a full example of calculating and graphing the RMSF values of a simulation.

## Conclusion and More Information

For more information on Amber masks, see Section 20.1 "Amber Masks" (pages 371-374) in the Amber 16 Reference Manual <http://ambermd.org/doc12/Amber16.pdf>

For more information on list splitting in python, see http://stackoverflow.com/questions/509211/explain-pythons-slice-notation. 

For more information on pytraj, check out the following pages:  
Github: <https://github.com/Amber-MD/pytraj>  
Webpage: <http://amber-md.github.io/pytraj/latest/index.html> - Check out their tutorials.  
API: <http://amber-md.github.io/pytraj/latest/_api/pytraj.html>  - Note that the function 'superpose' is defined in the class, not the function, section of the API.

For more information on matplotlib and pyplot, check out the following pages:  
Github: <https://github.com/matplotlib/matplotlib>  
Website: <http://matplotlib.org/index.html> - check out the 'docs' tab for links to a user guide, inside of which is a pyplot tutorial.  
Plotting commands summary: <http://matplotlib.org/api/pyplot_summary.html>  
Plotting API: <http://matplotlib.org/api/pyplot_api.html>  
