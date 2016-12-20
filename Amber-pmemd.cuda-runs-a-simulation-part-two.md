## Running the right simulations

#### Running multiple simulations
In part one we ran an energy minimization on our system (protein, water molecules, ...), but we are not finished yet. We are going to run four more simulations, each one starting where the previous one left off. The total five simulations are the following:

1. Energy minimization of the system (steepest decent, conjugate gradient algorithms)
2. Canonical ensemble (NVT) simulation with restraints on protein movement
3. Isothermal-isobaric ensemble (NPT) simulation with restraints on protein movement
4. Isothermal-isobaric ensemble (NPT) simulation with no restraints (buffer, refining)
5. Isothermal-isobaric ensemble (NPT) simulation with no restraints

Simulation five is what is used in research and analysis of the system.

#### Configuration files for each simulation

Under the Code section of this repository you can find the configuration files for each simulation including `emin.in`. The other four files have more tags in them than in `emin.in`. I've outlined one of those files below.
```
File name: npt1.in
----------------------
 &cntrl
  imin=0,                             <- runs a molecular dynamics simulation (no minimization)

  irest=1,                            <- restarts the simulation from a previous simulation
  ntx=5,                              <- reads both coordinates and velocities from the input file
  ntwprt=0,                           <- records all the atoms in the system into the trajectory (.nc)
  ntpr=2000,                          <- prints out the .out/.info files every 2000 steps
  ntwr=2000,                          <- prints out the restart file every 2000 steps
  ntwx=2000,                          <- prints out the coordinates (.nc) every 2000 steps
  ioutfm=1,                           <- sets format of .nc to Binary NetCDF trajectory
  iwrap=1,                            <- makes a better visual structure, at cost of affecting some calculations
  ntf=2,                              <- omits bond interactions involving H-atoms from force calculations

  cut=9,                              <- sets nonbonded cutoff to 9 Angstroms
  ntc=2,                              <- constrains H-bonds for SHAKE calculations
  ntb=2,                              <- constant pressure periodic boundary
  ntr=1,                              <- adds restraints to the system
  restraintmask='(:1-468@CA,C,N)',    <- restrains these atoms (backbone atoms of protein)
  restraint_wt=3,                     <- sets the weight of the restraint is 3 kcal/mol-A^2. 

  ntt=3,                              <- uses Langevin dynamics for temperature scaling
  gamma_ln=5,                         <- sets collision frequency to 5 ps^-1 for Langevin dynamics
  tempi=0.0,                          <- has no effect when ntx>3
  temp0=310.0,                        <- keeps temperature at 310 K 
  ig=-1,                              <- uses a random seed for the pseudo-random number generator used for Langevin dynamics

  ntp=1,                              <- uses Isotropic position scaling for pressure scaling
  pres0=1.0,                          <- keeps pressure at 1 bar
  taup=1.0,                           <- sets pressure relaxation time to 1 ps
  barostat=1,                         <- uses a Berendsen barostat to control the pressure

  nstlim=500000,                      <- performs 500,000 steps
  dt=0.002,                           <- sets size of each step to 0.002 ps.

  nmropt=0,                           <- does not change any variables during the simulation
 &end
```

#### pmemd.cuda commands to run all five simulations

Run the following commands as shown below in the bash shell.

```
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i emin.in -o emin.out -p amber.prmtop -c amber.inpcrd -r emin.rst -ref amber.inpcrd -l emin.log -inf emin.mdinfo
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i nvt.in -o nvt.out -p amber.prmtop -c emin.rst -r nvt.rst -x nvt.nc -ref emin.rst -l nvt.log -inf nvt.mdinfo
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i npt1.in -o npt1.out -p amber.prmtop -c nvt.rst -r npt1.rst -x npt1.nc -ref nvt.rst -l npt1.log -inf npt1.mdinfo
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i npt2.in -o npt2.out -p amber.prmtop -c npt1.rst -r npt2.rst -x npt2.nc -ref npt1.rst -l npt2.log -inf npt2.mdinfo
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i run.in -o run.out -p amber.prmtop -c npt2.rst -r run.rst -x run.nc -ref npt2.rst -l run.log -inf run.mdinfo
```

Make sure all the necessary files are in the current directory. We use `CUDA_VISIBLE_DEVICES="1"` to specify what GPU we want to run each command. We also use the previous restart file as the starting coordinates in the next command. Furthermore, the trajectory of our system (.nc) will be recorded for all simulations except the energy minimization. The trajectory is another output file of the system, and we will use this output file in our analysis.

#### Keeping track of your simulations

The first four simulations will take about an hour to complete. At 100 ns, the fifth simulation will take a little over 30 hours to finish on this machine for a large protein (500 residues). 

To see how far along the simulation is, run the following command in the bash shell:
```
$ tail -f run.out
```
This file will be continually updated by the simulation and will display how many steps the simulation has gone through thus far. If the simulation is stopped prematurely for some reason (e.g. accidentally shut-down the computer while a simulation was still running), you can restart the simulation from where it left off using the restart file instead of from the last simulation. In this case, however, you will need to append, not overwrite, output files. 

## Conclusion and More Information
For more information on the tags/information in the configuration file, see sections 18.3-18.8 (pages 306-329) in the Amber 16 Reference Manual. <http://ambermd.org/doc12/Amber16.pdf>

For more information on energy minimization algorithms (steepest descent, conjugate gradient), see <https://en.wikipedia.org/wiki/Gradient_descent> and <https://en.wikipedia.org/wiki/Conjugate_gradient_method>.

For more information on the canonical ensemble (NVT), see <https://en.wikipedia.org/wiki/Canonical_ensemble>.

For more information on the isothermal-isobaric ensemble (NPT), see <https://en.wikipedia.org/wiki/Isothermal%E2%80%93isobaric_ensemble>.

