## Mutating Amino Acids

#### Overview
First we're going to create a script that will open our protein in Chimera, mutate the amino acids, and save a new file. Then we are going to run this script with Chimera and check out the results.

#### Writing the script file
The script file will look something like the file displayed below.
```
File name: chi.cmd
--------------------
open protein.pdb     <- Opens your protein file 'protein.pdb'
swapaa ALA #0:136    <- Mutates the 136th residue to an alanine 
swapaa TYR #0:247    <- Mutates the 247th residue to a tyrosine
write 0 mutant.pdb   <- Saves your mutated protein as 'mutant.pdb'
```

#### Executing the script file in bash
Once the script file is created, we are going to run the following command in the bash shell.
```
$ chimera --nogui chi.cmd > chi.log
```
Make sure the shell is open in the same directory as `chi.cmd` and `protein.pdb` otherwise this command will give an error.

#### Checking the results of the script file
We can check `chi.log` to see the dialogued produced by Chimera while running our script. We can also open `mutant.pdb` in PyMOL or gedit. This file was created from `protein.pdb` and should have the following mutations:  
* residue 136 -> alanine
* residue 247 -> tyrosine  

You do not have to specify what the residue originally was when using the `swapaa` command. You can include multiple `swapaa` commands in your file. Amino acids are referred to using their three letter code in the script e.g. ALA, TYR...

## More Information

UCSF Chimera can be downloaded from <https://www.cgl.ucsf.edu/chimera/>.  

A user guide for their specific commands can be found at <https://www.cgl.ucsf.edu/chimera/docs/UsersGuide/framecommand.html>.

Thanks for reading. -Ylok