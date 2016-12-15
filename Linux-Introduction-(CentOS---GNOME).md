## Getting started

Hit the power button to turn on the computer. At different stages in the boot process you will be able to enter into the BIOS or change the kernel (i.e. OS) to a previous version. Eventually you will reach the login screen and be able to enter into the desktop.

The desktop has a tool-bar (similar to MacBooks/macOS). If you click on 'Activities' in the top-left corner of the screen you can see all the windows open on the current desktop. Also from this elevated view you can view more of your applications, look at notifications, and manage your desktops. The time/date and the shutdown button can be found on the top bar as well.

**Note:** Ctrl+Alt+Up/Down-Arrow shifts between desktops.

Some key applications you may want to download and/or put on your toolbar are:
* **Firefox** to browse the web
* **Files** to view your files
* **Gedit** to write any type of file
* **Utilities Manager** to monitor your computer
* **Terminal** to run commands and scripts

## Terminal
[Text describing this section]

[Text describing first code section]
```
$ sensors
$ nvidia-smi
$ watch -n3 sensors
$ watch -n4 'sensors && nvidia-smi'
$ top
```
**Note:** Hold the keys 'Ctrl + C' to end a command that is running in the terminal.

[text for next code section]
```
$ ls
$ ls -trl
$ ll
$ cd ~
$ cd ..
$ cd <relative-path>
$ cd /<absolute-path>
```
**Note:** `.` represents the current directory the terminal is occupying. `.`/`~`/`..` can be combined in a relative or absolute path. 

[text for final code section]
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

Some of the commands shown here like `ls` or `cd` are a part of the Bourne-Again Shell (bash). Bash is a scripting language and can be used to automate program executions. Apart from a few scripts, however, we do not use bash for molecular dynamics/modelling. But knowing how to interact with the terminal to check temperatures, run simulations, and access the python interpreter will be important for md/m. 

**Note:** You can open a terminal inside the directory your are currently viewing with Files by right-clicking inside the application itself and selecting the appropriate option.

## A Linux Story: Updating Graphics Drivers
(more to come)