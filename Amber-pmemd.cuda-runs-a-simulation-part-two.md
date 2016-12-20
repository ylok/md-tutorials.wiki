## Running the right simulations

#### Next step
In part one we ran an energy minimization on our system (protein, water molecules, ...), but we are not finished yet. We are going to run four more simulations, each one starting where the previous one left off.

...  
...  
...  

#### Input files

Under the Code section of this repository you can find the input files for each simulation including the energy minimization. These input files have more tags in them than in `emin.in`.
```
File name: npt1.in
----------------------
 &cntrl
  imin=0,

  irest=1,
  ntx=5,
  ntwprt=0,  
  ntpr=2000,
  ntwr=2000,
  ntwx=2000, 
  ioutfm=1,
  iwrap=1,
  ntf=2,

  cut=9,
  ntc=2,
  ntb=2,
  ntr=1,
  restraintmask='(:1-468@CA,C,N)',
  restraint_wt=3,

  ntt=3, 
  gamma_ln=5,
  tempi=0.0,
  temp0=310.0,
  ig=-1,

  ntp=1,
  pres0=1.0,
  taup=1.0, 
  barostat=1,

  nstlim=500000,
  dt=0.002, 

  nmropt=0,
 &end
```

#### pmemd.cuda commands

...  
...  
...  


## Conclusion and More Information
For more information on the different tags/information in the configuration file, see sections 18.3-18.8 (pages 306-329) in the Amber 16 Reference Manual. <http://ambermd.org/doc12/Amber16.pdf>

For more information on energy minimization algorithms (steepest descent, conjugate gradient), see <https://en.wikipedia.org/wiki/Gradient_descent> and <https://en.wikipedia.org/wiki/Conjugate_gradient_method>.

For more information on the canonical ensemble (NVT), see <https://en.wikipedia.org/wiki/Canonical_ensemble>.

For more information on the isothermal-isobaric ensemble (NPT), see <https://en.wikipedia.org/wiki/Isothermal%E2%80%93isobaric_ensemble>.