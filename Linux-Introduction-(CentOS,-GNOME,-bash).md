## Getting started

#### The boot process
Hit the power button to turn on the computer. At different stages in the boot process you will be able to enter into the BIOS or change the kernel (i.e. OS) to a previous version. Eventually you will reach the login screen and be able to enter into the desktop.

#### Navigating the OS and GUI shell
The desktop has a tool-bar similar to that found in MacBooks/macOS. If you click on 'Activities' in the top-left corner of the screen you can see all the windows open on the current desktop. Also from this elevated view you can view more of your applications, look at notifications, and manage your desktops. Use the keyboard shortcut Ctrl+Alt+Up/Down-Arrow to shift between desktops. The time/date and the shutdown button can be found on the top bar as well.

#### Applications
Some key applications you may want to download and/or put on your toolbar are:
* **Firefox** to browse the web
* **Files** to view your files
* **Gedit** to write files
* **Utilities Manager** to monitor your computer
* **Terminal** to run commands and scripts

## The terminal and bash shell
#### What is it?
The terminal application is another way for you to interact with the operating system apart from the graphical user interface. It is text-based and allows you to manipulate files, execute programs, check hardware sensors or network connections, and a host of other things. There are different types of shells (or programming languages) that can be run inside the terminal. The default shell on our computer, and the one we will be talking about for this tutorial, is bash. Try some of the commands below to see what they can do.

#### Checking temperatures and processes
Use these commands to check important system information, such as temperatures of components and what processes are currently running. Hold the keys 'Ctrl + C' to end a command that is running in the terminal.
```
$ sensors                              <- displays temperatures of the CPU
$ nvidia-smi                           <- displays temperatures and other information of the GPUs
$ watch -n3 sensors                    <- Every three seconds, displays temperatures of the CPU
$ watch -n4 'sensors && nvidia-smi'    <- Every four seconds, displays temperatures and other information of the CPU and the GPUs
$ top                                  <- Every couple of seconds, displays the processes currently running on the machine
```

#### Maneuvering through the file system 
These commands allow you to navigate through the file system and change the current directory of the shell. 
```
$ ls             <- Displays the contents of the current directory
$ ll             <- Displays the contents of the current directory (more detail)
$ ls -trl        <- Displays the contents of the current directory (more detail). This code is an example of using options with a command.
$ echo $PWD      <- Outputs the current directory path
$ cd ~           <- Changes the current directory to the home directory of the user
$ cd ..          <- Changes the current directory to the parent directory of the current directory
$ cd foo         <- Changes to a folder named 'foo' inside the current directory. This code is an example of using 'cd' with a relative path
$ cd /foo        <- Changes to a folder named 'foo' located in the root ('/') directory. This code is an example of using 'cd' with an absolute path
$ cd .           <- '.' represents the current directory. Therefore this command changes to the current directory.
```

#### Running programs
Programs and scripts can be executed from the command line, as shown below.
```
$ gedit              <- Opens gedit 
$ pymol              <- Opens PyMOL
$ vmd                <- Opens VMD
$ nvidia-settings    <- Opens Nvidia-settings application. More information about the GPUs can be viewed here
$ python             <- Opens python interpreter
$ nano               <- Opens nano, a text editor that runs inside the shell
$ vim                <- Opens vim, another text editor that runs inside the shell
$ man ls             <- Displays the documentation for ls  
$ ./run_simulation   <- Executes a script titled 'run_simulation'. 
```

#### Why you should (or should not) learn bash.
The terminal is a powerful tool that can increase your efficiency when doing molecular dynamics/modeling tasks. It is also deceptive. While it is necessary to understand how bash/the terminal works for these tutorials, a superficial knowledge will do. Knowing how to check temperatures, change directories, and run programs, all of which are explained here, are all you will need to run your own simulations. 

That said, the more comfortable you are with the terminal and Linux, the easier it will be to fix syntactical and other errors when they pop up and overall take care of your system. 

## Conclusion and more information
For a more in-depth tutorial to bash, check out <http://www.tldp.org/LDP/Bash-Beginners-Guide/html/> 

Thanks for reading. -Ylok.