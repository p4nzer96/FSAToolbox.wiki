# Installation
## Windows
The tool is per-compiled for windows, so python is not needed.  

To download go to:  
https://github.com/p4nzer96/Automi/releases/latest  

Click "FSAToolbox_setup.exe" to download the installer.  

Run the setup.  

## Other platforms / python
On other platforms, the tool can run if python is installed.    
On the initial page, click on the green "CODE" button (on the right):  

![down_alt1](images/Getting_started/download_alt1.jpg) 

Then, click on "Download ZIP":  

<img src="images/Getting_started/downlaod_alt2.jpg" width="300">

Extract the ZIP where you want and start the tool by going in Automi-main and run "cli_main.py".  

# Getting started
Start the tool by running FsaToolbox in the desktop (or by running the script, if not in windows).  

![splashscreen](images/Getting_started/splashscreen.jpg)

The software comes packaged with some examples. These are saved in the "Examples" folder inside the installation path.  

Upon the first run, the example folder should be already selected, we can show the example FSAs by typing:  

```
ldir
```

![ldir](images/Getting_started/ldir.jpg)

The examples should show up. (Note: the examples show in the image can change on different releases of the tool)

Now load the fsa "G0.txt" with the command

```
load G0.txt
```
We can see the loaded FSAs with the command:
```
list
```
![list](images/Getting_started/lsit.jpg)

We can print the FSA with the command:
```
show G0
```
![show](images/Getting_started/show.jpg)
We can, for example compute the proprieties of the FSA with the commands:

```
reach G0
coreach G0
blocking G0
trim G0
dead G0
reverse G0

```

![analysis](images/Getting_started/analysis.jpg)

# Build an FSA
The software can load .txt or .json files manually created or generated with the excel-like interface (not packaged in this install).  
Another way is to use the wizard inside the software ("build" command).  


# Using FSA functions
For this example, let's consider two FSAs:
![example2](images/Getting_started/example_automaton_2.jpg)

We can build them in the tool or load them from the given examples:
![cc_load](images/Getting_started/cc_ex%20load.jpg)

Now to compute the concurrent composition between the two FSAs use the command:
```
cc G2 G0 G1
```
Where:
- cc is the name of the function;
- G2 is the name given to the output of the function;
- G0 is the first input;
- G1 is the second input.

After that, we can print the result FSA with:
```
show G2
```
![cc_show](images/Getting_started/cc_show.jpg)

and/or save it to file:
```
save G2 G2.txt
```
Where:
- G2 is the name of the FSA that we want to save;
- G2.txt is the name of the file. (The software also supports .json files)  
Note: to save the FSA in a different location we can change the default location or put the full path like:
```
save G2 C:\Users\Username\Desktop\G2.txt
```

# Loaded FSAs, events and path management

## FSAs management
When we load or build a FSA, they will go on a list of "loaded FSA". Of course we can use the functions only on loaded FSAs.  
To see this list, use the command:
```
list
```
All the events proprieties are synchronized, this means that we cannot have an event "a" observable in one FSA and an event "a" not observable in another FSA.

When a conflict is found (building or loading a FSA), a prompt will be shown to choose the proprieties that we want to keep:
![eventproprconfl](images/Getting_started/events_prop_conflict.jpg)
We can select with "1" or "2" the desired proprieties.

We can list all the events that are currently loaded with the command:
```
elist
```
This will show all the events with their relative proprieties:
![elist](images/Getting_started/elist.jpg)

## Path
This path is used to load and save FSAs rapidly, without putting the full path of the file.  
By default the software selects the Example folder inside the installation path.  
The path is printed when the tool is started, but can be printed with the command:
```
showdir
```
![showdir](images/Getting_started/showdir.jpg)

The path can be changed with the command:
```
cd
```
This command supports full and relatives paths:
![chdir](images/Getting_started/chdir.jpg)

We can also see the files that are inside the current path with:
```
ldir
```
![ldir_2](images/Getting_started/ldir2.jpg)

For other functionalities use the "help" command to list the available ones.