## More comments
#### Assigning a simulation to a specific GPU
Prefix the full `pmemd.cuda` command with `CUDA_VISIBLE_DEVICES="X"` to specify what GPU we want to run each command, where X represents the number of the GPU that you are assigning the command to. 
```
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i ...
```
You can use the `nvidia-smi` command to check what GPU is currently running what process/command.

#### Keeping track of your simulation

The first four simulations will take about an hour to complete. At 100 ns, the fifth simulation will take a little over 30 hours to finish on this machine for a large protein (500 residues). Apart from monitoring the temperatures of the CPU/GPUs, to see how far along the simulation is run the following command in the bash shell:
```
$ tail -f run.out
```
This file will be continually updated by the simulation and will display how many steps it has gone through thus far. It will also display other information related to the output file. When the simulation finishes, this file will stop updating and you will have to tail the next simulation.

#### What if my simulation stops prematurely?

If the simulation is stopped prematurely for some reason (e.g. accidentally shut-down the computer while a simulation was still running), you can restart the simulation from where it left off instead of from the last simulation. To do this, use the most recent restart file (.rst) output by the simulation that was cut short as the input coordinates for a new `pmemd.cuda` command. Also change the command so it appends, not overwrites, output files. You may also need to change the length of the simulation in the configuration file . Otherwise keep everything else the same.

#### Outputting the date
It may be a good idea to output the time and date between simulations. This output allows you to keep track of when you ran each simulation in case you need to know in the future. 
```
$ echo "$(date +%Y%m%d_%H%M%S): simulation 1 of 5"
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i ...
$ echo "$(date +%Y%m%d_%H%M%S): simulation 2 of 5"
$ CUDA_VISIBLE_DEVICES="1" pmemd.cuda -O -i ...
$ ...
```
Save the ouput in a text document before closing the bash shell with the information.

## Conclusion and more information

For more information on `pmemd.cuda`, see section 18.2 "File Usage" (pages 306-307) of the Amber 16 Reference Manual. http://ambermd.org/doc12/Amber16.pdf

Thanks for reading. -Ylok