# Installation
## Windows
The tool is per-compiled for windows, so python is not needed.  
To download go to:  
https://github.com/p4nzer96/Automi/releases/latest  
Click "basicCLI-windows.zip" to download the zip file.
Extract the zip file where you want.  
Run the tool by going in basicCLI and run basicCLI.exe  
To use Windows Terminal start the program from within Windows Terminal or run "Start with WT.bat". 

## Other platforms / python
On other platforms, the tool can run if python is installed.  
On the initial page, click on the green "CODE" button (on the right):

![down_alt1](images/Getting_started/download_alt1.jpg)

Then, click on "Download ZIP":

<img src="images/Getting_started/downlaod_alt2.jpg" width="300">

Extract the ZIP where you want and start the tool by going in Automi-main and run "basicCLI.py".

# Getting started
To get a better experience, start the tool with "Start with WT.bat", this will use Windows Terminal.  
Otherwise, just launch basicCLI.exe. This will use the old cmd in windows with worse font.

![splashscreen](images/Getting_started/splashscreen.jpg)

The tool will create a folder inside the user's Documents folder, in this example, it's in C:\Users\loide\Documents\FsaToolbox.

To follow the example, move the files given in the "Examples" folder inside this folder.


After that run the command "ldir" to show all the files present in the current working directory
```
ldir
```


![ldir](images/Getting_started/ldir.jpg)

The examples should show up. (Note: the examples show in the image can change on different releases of the tool)

Now load the fsa "G0.json" with the command

```
load G.fsa
```
We can see the loaded FSAs with the command:
```
list
```
![list](images/Getting_started/lsit.jpg)

We can print the FSA with the command:
```
show G
```
![show](images/Getting_started/show.jpg)
We can, for example compute the proprieties of the FSA with the commands:

```
reach G
coreach G
blocking G
trim G
dead G
reverse G

```

![analysis](images/Getting_started/analysis.jpg)

# Build an FSA
There are several ways to build a fsa file that can be used inside the tool.  
The tool works with .fsa files, which are .json files that can be edited manually (not recommended).  
The tool can also load .txt files generated with the Desuma software.  
Furthermore, an FSA can be build directly inside the tool by using the command:
```
build G
```
Where "G" is the name of the FSA.  

Let's consider the example:  
![example_automaton1](images/Getting_started/example_automaton_1.jpg)

First of all, start the interactive procedure with the command:
```
build G
```
![states](images/Getting_started/states.jpg)
The tool will ask first the list of the states.  
We need to write all the states of out FSA, each one separated by a space, and press ENTER.

The tool will ask for the proprieties of our states:
![states_prop](images/Getting_started/states_prop.jpg)
In this case we have x0 as an initial state and x1 as a final state.  
In this example we don't care about the "forbidden" proprieties, we have two possibilities:
- press ENTER, in this case the propriety "forbidden" will be set to False in every state;
- insert "-" and press ENTER, in this case the propriety "forbidden" will NOT be set.
In the second case, functions that use this propriety will give an error.  
(Note: there is a command to set or change the proprieties of a FSA after).

After, the tool will ask for a list of events with the relative proprieties:
![evengs](images/Getting_started/events.jpg)

The last step is to insert the transitions.  
The format is: initial_state event final_state.
After each transition press ENTER.  
At the end, insert "-" and press ENTER to finish.
![trans](images/Getting_started/trans.jpg)

We can now show our new FSA:  
```
show G
```

![builtFSA](images/Getting_started/builtFSA.jpg)

# Using FSA functions
For this example, let's consider two FSAs:
![example2](images/Getting_started/example_automaton_2.jpg)

We can build them in the tool or load them from the given examples:
![cc_load](images/Getting_started/cc_ex%20load.jpg)

Now to compute the concurrent composition between the two FSAs use the command:
```
cc G2 CC_G0 CC_G1
```
Where:
- cc is the name of the function;
- G2 is the name given to the output of the function;
- CC_G0 is the first input;
- CC_G1 is the second input.

After that, we can print the result FSA with:
```
show G2
```
![cc_show](images/Getting_started/cc_show.jpg)

and/or save it to file:
```
save G2 G2.fsa
```
Where:
- G2 is the name of the FSA that we want to save;
- G2.fsa is the name of the file.  
Note: to save the FSA in a different location we can change the default location or put the full path like:
```
save G2 C:\Users\Username\Desktop\G2.fsa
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
The tool starts by creating a path in the users's Documents folder.  
This path is used to load and save FSAs rapidly, without putting the full path of the file.  
The path is printed when the tool is started, but can be printed with the command:
```
showdir
```
![showdir](images/Getting_started/showdir.jpg)

The path can be changed with the command:
```
chdir
```
This command supports full and relatives paths:
![chdir](images/Getting_started/chdir.jpg)

We can also see the files that are inside the current path with:
```
ldir
```
![ldir_2](images/Getting_started/ldir2.jpg)

For other functionalities use the "help" command to list the available ones.

# Edit loaded FSA
Let's consider a case in which we have loaded the FSA on the left and we want to remove a state to transform it in the FSA on the right:
![example_3](images/Getting_started/example_automato_3.jpg)
In this example we have to:
- Change the transition between x0 and x2
- Remove the state x3

To change the transition we need firstly to add another transition and then after remove the old one. (The order of these operation is not important)

To add the transition from x1 to x0 with label a we have to use the command:
```
addtrans G x1 a x0
```
Where:
- G is the name of the FSA;
- x1 is the starting state;
- a is the label of the event;
- x2 is the final state.

To remove the unwanted transition:
```
rmtrans G x0 a x1
```

To remove the state x3:
```
rmstate G x3
```
Where:
- G is the name of the FSA;
- x3 is the name of the state that will be removed.