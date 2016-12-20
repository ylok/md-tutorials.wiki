## How to execute pmemd.cuda
#### Overview

The first step to running a simulation is making a configuration file that will dictate how the molecular dynamic algorithm runs. Then we run the simulation on a set of input files (.prmtop and .inpcrd). We will also specify what GPU we want to run the simulation. 

#### Making a configuration file
Your first control file may look something like this:
```
File name: emin.in
----------------------------
 &cntrl
  imin = 1, 

  ncyc=1000,
  irest=0,
  ntx=1,
  ntwprt=0,
  ntpr=100,
  
  cut=9,
  ntb=1,  
  
  maxcyc=10000, 
/
```
This configuration file tells the molecular dynamics algorithm to run an energy minimization on the structure.

#### Running pmemd.cuda

To start the energy minimization (emin.in), run execute the following command in the bash shell:
```
$ pmemd.cuda -O -i emin.in -o emin.out -p amber.prmtop -c amber.inpcrd -r emin.rst -ref amber.inpcrd -l emin.log -inf emin.mdinfo
```
Make sure `emin.in` and your input files `amber.prmtop` and `amber.inpcrd` are in the current directory otherwise the simulation will fail.  

The command will make several output files including `emin.out`, `emin.rst`, `emin.log`, and `emin.mdinfo`. Each of these provides different information from the run. The `-O` means the command will overwrite the output files if they exist.

## Conclusion and More Information

For more information on `sander` and `pmemd.cuda`, see sections 18 "sander" (pages 305-354) and 19 "pmemd" (page 355-370) in the Amber 16 Reference Manual. <http://ambermd.org/doc12/Amber16.pdf>

For more information on the command options and input/output files from `sander` and `pmemd.cuda`, see section 18.2 "File Usage" (pages 306-307) of the reference manual.

Thanks for reading. Now let's move on to part two. -Ylok
