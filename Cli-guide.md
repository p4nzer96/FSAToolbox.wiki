# How to use the CLI

# Commands
## ??
| commands   | description                                 |
| ---------- | ------------------------------------------- |
| changepath | Changes the default path                    |
| path       | Prints the current working path             |
| load       | Loads a fsa                                 |
| save       | Saves a fsa to a file                       |
| rm         | Removes a loaded fsa                        |
| build      | Starts an interactive script to build a fsa |
| show       | Prints the structure of the fsa             |
| list       | Print the list of the loaded FSAs           | 

### changepath: 
Changes the current working path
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

### rm
Removes a loaded fsa:  
	Usage:  
	```
	rm fsaName
	```  
	Example:  
	```
	rm G0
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
| addevent  | Adds an event to a fsa          |
| rmevent   | Removes a event from a fsa      |
| addtrans  | Add a transition in a fsa       |
| rmtrans   | Removes a transition from a fsa |
| elist     | List events                     | 
| editevent | Edit event                                |

### addstate
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### rmstate
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### addevent
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### rmevent
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### addtrans
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### rmtrans
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### elist
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### editevent
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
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
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### coreach
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### blocking
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### trim
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### dead
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### reverse
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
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
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### fm
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### diag
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### nfa2dfa
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```  
### supervisor
Prints the structure of the fsa:  
	Usage:  
	```  
	-  
	```  
	Example:  
	```  
	-  
	```