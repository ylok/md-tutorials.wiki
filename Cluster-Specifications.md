## Hardware
**Motherboard** Gigabyte Z170X-Gaming G1  
**CPU** Intel i7-6700K   
**Power Supply** Lepa G-Series 1600W  
**GPU** Corsair / MSI Hydro GFX-GTX 980Ti  (Quantity: 4)  
**CPU Cooler** Corsair H60  

Other components include a 128 GB SSD for the operating system, 64 GB of RAM (4x16GB), a 5 TB hard-drive, and a monitor. The components fit barely inside a Rosewill Nighthawk 117 casing (25" x 24" x 12").

## Software
**Operating System** Linux  
**Linux Distribution** CentOS 7  
**Graphical User Interface** GNOME  
**Browser** Firefox  
**Molecular Dynamics/Modelling Software**  
PyMOL, Chimera, Autodock, Autodock Vina, Amber 16, VMD, Python 2.7 (Anaconda distribution), pytraj module for python

## Notes about the system

The cost for the system was about $5000. With this build, each GPU and the CPU had it's own liquid cooling system. We changed some of the fans around as well as the direction of some of the fans (intake vs outtake) to fit everything in the case and ensure good air-flow. Still, with all four GPU's running, temperatures can reach over 70 degrees Celsius. For us, 80+ was the danger-zone. Therefore we needed to be careful when running our simulations overnight. Taking off the side-panel facing all the components increases air-flow and helps reduce the temperature by 10 or more degrees Celsius. However, removing the panel also exposes the system to more dust.

Each GPU on our cluster can run one simulation and therefore four different simulations can be running simultaneously. A 100 ns simulation of a 500-residue protein that is explicitly solvated on our system takes a little over 30 hours to complete. Its memory footprint is about 13 GB. Be careful of where these files are being saved so as to not overflow the SSD. Also, longer simulations may have trouble loading into RAM. These files however can be cut into smaller chunks in python. Note that each GPU could run more than one simulation at a time by switching back and forth between them. But running more that one simulation on a single GPU would extend the time it takes for any one to finish.

Overall, we've been happy with the system we've built. The components barely fit into the Rosewill case although the case is already huge. Temperatures are also a concern when all four GPUs are running a simulation. Lately, we have not run more than two simulations at a time. Cutting back on the number of GPUs from four to two could solve both problems as well as reduce the price of the machine by $1500. However having four GPUs has given us more capacity and extra flexibility when we've needed it, especially when we are running multiple one microsecond simulations that take over two weeks to finish.

For more information on using Amber with other types of GPUs check out there website at <http://ambermd.org/gpus/> and <http://ambermd.org/gpus/benchmarks.htm> 

Thanks for reading. Ylok.