# How to use the CLI

# Commands
## Basic commands 
| commands   | description                                 |
| ---------- | ------------------------------------------- |
| chdir      | Changes the default path                    |
| showdir    | Prints the current working path             |
| ldir       | Show the content of the current working directory |
| load       | Loads a fsa                                 |
| save       | Saves a fsa to a file                       |
| remove     | Removes a loaded fsa                        |
| build      | Starts an interactive script to build a fsa |
| show       | Prints the structure of the fsa             |
| list       | Print the list of the loaded FSAs           | 

### changepath: 
**Description* Changes the current working path
	Usage:  
	```
	changepath newpath
	```  
	Example:  
	```
	changepath "C:/Automata"
	```  
	Notes:  
	In windows use // instead or /, like: C://Automata
	or put the path inside brakets, like: "C:/Automata"

### path:
Prints the current working path:  
	Usage:  
	```
	path
	```  
### load:  
Loads a fsa:  
	Usage:  
	```
	load fsaName fileName
	```  
	Example:  
	```
	load G0 G0.fsa
	```  
	Notes:  
	- This command can load from the current working path or from an absolute path.  
	- If the fsaName is not specified, the fsa will be loaded with the file name.  
	- .fsa, .txt and .json extensions are supported.  
	Other examples:  
		load G0.txt (loads G0.txt from the current path with G0 as the name)  
		load "C:\Automata\G0.fsa" (loads G0.fsa with G0 as the name)  
		

### save:
Saves a fsa to a file:  
	Usage:  
	```
	save fsaToSave nameOfTheFile
	```  
	Example:  
	```
	save G0
	```  
	Optional Arguments:  
	-a Use absolute path, used to save an fsa not in the current working directory.  
	Example: save "C:/Automata" -a

### remove
Removes a loaded fsa:  
	Usage:  
	```
	remove fsaName
	```  
	Example:  
	```
	removefsa G0
	```  

### build
Starts an interactive script to build a fsa:  
	Usage:  
	```
	build fsaName
	```  
	Example:  
	```
	build G0
	```  
### show
Prints the structure of the fsa:  
	Usage:  
	```
	show fsaName
	```  
	Example:  
	```
	show G0
	```  
### list
Print the list of the loaded FSAs.  
	Usage:  
	```
	list
	```  


## Fsa edit
| commands  | description                     |
| --------- | ------------------------------- |
| addstate  | Adds a state to a fsa           |
| rmstate   | Removes a state from a fsa      |
| editstate | Edit state
| addevent  | Adds an event to a fsa          |
| rmevent   | Removes a event from a fsa      |
| addtrans  | Add a transition in a fsa       |
| rmtrans   | Removes a transition from a fsa |
| elist     | List events                     | 
| editevent | Edit event                                |

### addstate
Adds a state to a fsa:  
Usage:  
```  
addstate fsa_name state_name  
```  
Example:  
```  
addstate G0 x0  
```  
Optional arguments:
-i set state as initial  
-f set state as final  
-fb set state as forbidden  
### rmstate
Removes a state from a fsa:  
Usage:  
```  
rmstate fsa_name state_name  
```  
Example:  
```  
rmstate G0 x0  
```  
### editstate
Edits an event inside of a fsa:  
Usage:  
```  
editstate fsa_name state_name -options  
```  
Options:  
```  
-i set the state as initial  
-f set the state as final  
-fb set the state as forbidden 
```   
Example:  
```  
editstate G0 x0 -i
```  
### addevent
Adds an event to a fsa:  
Usage:  
```  
addevent fsa_name event_name  
```  
Example:  
```  
addevent G0 a  
```  
### rmevent
Removes a event from a fsa:  
Usage:  
```  
rmevent fsa_name event_name  
```  
Example:  
```  
rmevent G0 a  
```  
### addtrans
Add a transition in a fsa:  
Usage:  
```  
addtrans fsa_name initial_state event final_state  
```  
Example:  
```  
addtrans G0 x0 a x1  
```  
### rmtrans
Removes a transition from a fsa:  
Usage:  
```  
rmtrans fsa_name initial_state event final_state  
```  
Example:  
```  
rmtrans G0 x0 a x1  
```  
### elist
List events:  
Usage:  
```  
elist  
```  

### editevent
This function is used to edit an event that is loaded in the event list:  
Usage:  
```  
editevent event-name -options  
```  
Options:
- o set the event as observable
- c set the event as controllable
- f set the event as a fault event
Example:  
```  
editevent a -i  
```  

## Fsa analysis
| commands | description                         |
| -------- | ----------------------------------- |
| reach    | Compute the reachability of a fsa   |
| coreach  | Compute the co-rechability of a fsa |
| blocking | Compute if a fsa is blocking        |
| trim     | Compute if a fsa is trim            |
| dead     | Compute if a fsa has dead states    |
| reverse  | Compute if a fsa is reversable                                    |

### reach
This functions computes the reachability of a fsa:  
Usage:  
```  
reach fsa_name  
```  
Example:  
```  
reach G0  
```  
### coreach
This functions computes the co-reachability of a fsa:  
Usage:  
```  
coreach fsa_name  
```  
Example:  
```  
coreach G0  
```  
### blocking
This functions computes if the fsa is blocking:  
Usage:  
```  
blocking fsa_name  
```  
Example:  
```  
blocking G0  
```  
### trim
This functions computes if the fsa is trim:  
Usage:  
```  
trim fsa_name  
```  
Example:  
```  
trim G0  
```  
### dead
This functions computes if the fsa is dead:  
Usage:  
```  
dead fsa_name  
```  
Example:  
```  
dead G0  
```  
### reverse
This functions computes if the fsa is reversible:  
Usage:  
```  
reverse fsa_name  
```  
Example:  
```  
reverse G0  
```  
## Fsa functions
| commands   | description                                        |
| ---------- | -------------------------------------------------- |
| cc         | Compute the concurrent composition between two fsa |
| fm         | Compute the fault monitor of a fsa                 |
| diag       | Compute the diagnoser of a fsa                     |
| nfa2dfa    | Compute the equivalent dfa of a nfa                |
| supervisor | Compute the supervisor of a fsa                                                   |

### cc
This functions computes the concurrent composition between two FSAs:  
Usage:  
```  
cc output_fsa input1_fsa input2_fsa
```  
Optional arguments:
-v verbose output, this will print the steps of the algorithm
Example:  
```  
cc G2 G0 G1  
```  
### fm
This functions computes the fault monitor of the given fsa:  
Usage:  
```  
fm output_fsa input_fsa
```  
Example:  
```  
fm G1 G0  
```  
### diag
This function computes the diagnoser of a fsa:  
Usage:  
```  
diag output_fsa input_fsa
```  
Optional arguments:
-v verbose output, this will print the steps of the algorithm
Example:  
```  
diag G1 G0  
```  
### nfa2dfa
This functions computes the equivalent DFA of the given NFA:  
Usage:  
```  
nfa2dfa output_fsa input_fsa  
```  
Example:  
```  
nfa2dfa G1 G0  
```  
### supervisor
This functions computes the supervisor of an automaton G, given the specification automaton H:  
Usage:  
```  
supervisor output_fsa automaton_name specif_automaton_name  
```  
Optional arguments:
-v verbose output, this will print the steps of the algorithm
Example:  
```  
supervisor G1 G0 H  
```