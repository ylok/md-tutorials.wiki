## Getting started

Hit the power button to turn on the computer. At different stages in the boot process you will be able to enter into the BIOS or change the kernel (i.e. OS) to a previous version. Eventually you will reach the login screen and be able to enter into the desktop.

The desktop has a tool-bar (similar to MacBooks/macOS). If you click on 'Activities' in the top-left corner of the screen you can see all the windows open on the current desktop. Also from this elevated view you can view more of your applications, look at notifications, and manage your desktops. The time/date and the shutdown button can be found on the top bar as well.

**Note:** Ctrl+Alt+Up/Down-Arrow shifts between desktops.

Some key applications you may want to download and/or put on your toolbar are:
* **Firefox** to browse the web
* **Files** to view your files
* **Gedit** to write files
* **Utilities Manager** to monitor your computer
* **Terminal** to run commands and scripts

## Terminal: bash shell

#### What is it
The terminal application is another way for you to interact with the operating system apart from the graphical user interface. You can manipulate files, execute programs, check hardware sensors or network connections, and the list goes on. It is only text-based, but don't let that deter you. With practice you'll become more comfortable. 

There are different types of shells (or programming languages) that can be run inside the terminal. The default shell on our computer, and the one we will be talking about for this tutorial, is bash. Try some of the commands below to see what they can do.

#### Checking temperatures and processes
```
$ sensors
$ nvidia-smi
$ watch -n3 sensors
$ watch -n4 'sensors && nvidia-smi'
$ top
```
Commands like `sensors` and `nvidia-smi` allow you to view the temperatures of the CPU or GPUs. By adding `watch -nX` to the beginning of the command, the temperatures and other information will be updated every X seconds. The `top` command shows a list of the current processes and automatically updates every few seconds. Hold the keys 'Ctrl + C' to end a command that is running in the terminal.

#### Maneuvering through the file-system 
```
$ ls
$ ll
$ ls -trl
$ cd <relative-path>
$ cd /<absolute-path>
$ cd ~
$ cd ..
```
Commands like `ls` and `ll` display the contents of the directory where the shell is currently located. The `-trl` after `ls` are called options, and they can be used to modify the behavior of a specific command. `cd` allows you to change the directory you are in. You can use a relative or absolute path to move around, as well as special keywords such as `~` (the user's home directory) or `..` (the parent directory of the current one). `.` represents the current directory the terminal is occupying. `.`/`~`/`..` can be combined in a relative or absolute path. 

#### Running programs
```
$ gedit
$ nvidia-settings
$ pymol
$ vmd
$ gnuplot
$ python
$ R
$ nano
$ vim
$ man <command>
```
Different programs such as gedit or the python interpreter can be opened from the terminal with their own command. Programs you download can too be accessed this way, with some finagling. While `gedit` is a text-editor with a GUI, both `nano` and `vim` are text-editors that run inside the terminal. `man` acts like a manual and will display the documentation for a given command. For example, `man ls` and you can look up the effects of the different options mentioned earlier.

#### Conclusion and why you should (or should not) learn bash.
The terminal is a powerful tool that can increase your efficiency when doing molecular dynamics/modeling tasks. It is also deceptive. While it is necessary to understand how bash/the terminal works for these tutorials, a superficial knowledge will do. Knowing how to check temperatures, change directories, and run programs (all explained here) are all you will need to run your own simulations.

That said, the more comfortable you are with the terminal (and Linux in general), the easier it will be to fix errors when they pop up and take care of your system. For information on bash, including answers to questions such as how to know what shell you're running and what is the difference between an absolute and relative path, see "More Information" on the Home page.