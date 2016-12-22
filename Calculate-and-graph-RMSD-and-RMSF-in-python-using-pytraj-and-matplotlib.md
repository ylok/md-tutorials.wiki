## Calculate and graph
#### Calculate RMSD and RMSF in the pytraj module
With pytraj we can rather easily calculate certain statistics about our simulation such as the root-mean-square deviation (RMSD) of the backbone atoms of our simulation over time or the root-mean-square fluctuation (RMSF) of the backbone atoms in our simulation.
```
>>> ...
>>> rmsd_values=pt.rmsd(sim,mask="@CA,C,N")    <- Calculates RMSD values of backbone atoms in 'sim'
>>> rmsf_values=pt.rmsf(sim,mask="@CA,C,N")    <- Calculates RMSF values of backbone atoms in 'sim'
>>> ...
```

#### Graph data using the matplotlib module
We can then use the matplotlib module (included in the Anaconda distribution of Python 2.7), and specifically pyplot, to graph our results. See <http://amber-md.github.io/pytraj/latest/tutorials/rmsf.html> for a full example of calculating and graphing the RMSF values of a simulation.

## Conclusion and More Information

For more information on pytraj, check out the following pages:  
Github: <https://github.com/Amber-MD/pytraj>  
Webpage: <http://amber-md.github.io/pytraj/latest/index.html> - Check out their tutorials.  
API: <http://amber-md.github.io/pytraj/latest/_api/pytraj.html>  - Note that the function 'superpose' is defined in the class, not the function, section of the API.

For more information on matplotlib and pyplot, check out the following pages:  
Github: <https://github.com/matplotlib/matplotlib>  
Website: <http://matplotlib.org/index.html> - check out the 'docs' tab for links to a user guide, inside of which is a pyplot tutorial.  
Plotting commands summary: <http://matplotlib.org/api/pyplot_summary.html>  
Plotting API: <http://matplotlib.org/api/pyplot_api.html>  

Thanks for reading. -Ylok.