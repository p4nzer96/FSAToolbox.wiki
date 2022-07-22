
# Basic commands (Outdated version, please use "help" inside the program)

Commands used to create / delete a FSA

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

## chdir

**Description:** Changes the current working path

**Usage:**

 ```text
 chdir newpath
 ```  

 **Example:**

 ```text
 chdir C:/Automata
 ```  

## showdir

**Description:** Prints the current working path:  

**Usage:**

 ```text
 showdir
 ```  

## load  

**Description:** Loads a fsa  

**Usage:**

 ```text
 load fsaName fileName
 ```  

**Example:**  

 ```text
 load G0 G0.fsa
 ```  

**Other Examples:**

  ```text
  load G0.txt
  ```

  (loads G0.txt from the current path with G0 as the name)

  ```text
  load "C:\Automata\G0.fsa"
  ```

  (loads G0.fsa with G0 as the name)

**Notes:**  

- This command can load from the current working path or from an absolute path.  
- If the fsaName is not specified, the fsa will be loaded with the file name.  
- .fsa, .txt and .json extensions are supported.  

## save

**Description:** Saves a FSA to a file

**Usage:**  

 ```text
 save fsaToSave nameOfTheFile
 ```  

 **Example:**  

 ```text
 save G0
 ```  

 Optional Arguments:  

- ```-a``` Use absolute path, used to save an fsa not in the current working directory.  
**Example:** ```-save "C:/Automata" -a```

## remove

**Description:** Removes a loaded fsa  

 **Usage:**  

 ```text
 remove fsaName
 ```  

 **Example:**  

 ```text
 remove G0
 ```  

## build

**Description:** Starts an interactive script to build a fsa:  
**Usage:**  

 ```text
 build fsaName
 ```  

**Example:**  

 ```text
 build G0
 ```  

## show

**Description:** Prints the structure of the fsa

 **Usage:**  

 ```text
 show fsaName
 ```  

 **Example:**  

 ```text
 show G0
 ```  

## list

**Description:** Print the list of the loaded FSA

 **Usage:**  

 ```text
 list
 ```  

# Fsa edit

Commands used to edit a FSA

| commands  | description                     |
| --------- | ------------------------------- |
| addstate  | Adds a state to a fsa           |
| rmstate   | Removes a state from a fsa      |
| editstate | Edit state                      |
| addevent  | Adds an event to a fsa          |
| rmevent   | Removes a event from a fsa      |
| addtrans  | Add a transition in a fsa       |
| rmtrans   | Removes a transition from a fsa |
| elist     | List events                     |
| editevent | Edit event                      |

## addstate

**Description:** Adds a state to a FSA  
**Usage:**  

```text
addstate fsa_name state_name  
```  

**Example:**  

```text
addstate G0 x0  
```  

Optional arguments:

- ```-i``` set state as initial  
- ```-f``` set state as final  
- ```-fb``` set state as forbidden  

## rmstate

**Description:** Removes a state from a FSA

**Usage:**  

```text
rmstate fsa_name state_name  
```  

**Example:**  

```text  
rmstate G0 x0  
```  

## editstate

**Description:** Edits an event inside of a FSA

**Usage:**  

```text
editstate fsa_name state_name -options  
```  

**Options:**  

- ```-i``` set the state as initial  
- ```-f``` set the state as final  
- ```-fb``` set the state as forbidden

Note that the absence of the flag set the corresponding property as False

**Example:**  

```text  
editstate G0 x0 -i
```  

## addevent

**Description:** Adds an event to a FSA

**Usage:**  

```text  
addevent fsa_name event_name  
```  

**Example:**  

```text
addevent G0 a  
```  

## rmevent

**Description:** Removes a event from a fsa

**Usage:**  

```text
rmevent fsa_name event_name  
```  

**Example:**  

```text  
rmevent G0 a  
```  

## addtrans

**Description:** Add a transition in a FSA  

**Usage:**  

```text  
addtrans fsa_name initial_state event final_state  
```  

**Example:**  

```text
addtrans G0 x0 a x1  
```  

## rmtrans

**Description:** Removes a transition from a FSA

**Usage:**  

```text
rmtrans fsa_name initial_state event final_state  
```  

**Example:**  

```text
rmtrans G0 x0 a x1  
```  

## elist

**Descriprion** List the events  

**Usage:**  

```text
elist  
```  

## editevent

**Description:** This function is used to edit an event that is loaded in the event list

**Usage:**  

```text
editevent event-name -options  
```  

**Options:**

- ```- o``` set the event as observable
- ```- c``` set the event as controllable
- ```- f``` set the event as a fault event

**Example:**  

```text
editevent a -i  
```  

# Fsa analysis

Functions used to analyze the properties of a FSA

| commands | description                         |
| -------- | ----------------------------------- |
| reach    | Compute the reachability of a fsa   |
| coreach  | Compute the co-rechability of a fsa |
| blocking | Compute if a fsa is blocking        |
| trim     | Compute if a fsa is trim            |
| dead     | Compute if a fsa has dead states    |
| reverse  | Compute if a fsa is reversable      |

## reach

**Description:** This functions computes the reachability of a FSA

**Usage:**  

```text
reach fsa_name  
```  

**Example:**  

```text
reach G0  
```  

## coreach

This functions computes the co-reachability of a fsa:  
**Usage:**  

```text
coreach fsa_name  
```  

**Example:**  

```text
coreach G0  
```  

## blocking

**Description:** This functions computes if the fsa is blocking

**Usage:**  

```text
blocking fsa_name  
```  

**Example:**  

```text
blocking G0  
```  

## trim

**Description:** This functions computes if the fsa is trim

**Usage:**  

```text
trim fsa_name  
```  

**Example:**  

```text
trim G0  
```  

## dead

**Description:** This functions computes if the fsa has dead states

**Usage:**  

```text
dead fsa_name  
```  

**Example:**  

```text
dead G0  
```  

## reverse

**Description:** This functions computes if the fsa is reversible

**Usage:**  

```text
reverse fsa_name  
```  

**Example:**  

```text
reverse G0  
```  

# Fsa functions

Commands used to call functions on FSA

| commands   | description                                         |
| ---------- | --------------------------------------------------  |
| trimfsa    | Computes the trim of a fsa                          |
| cc         | Computes the concurrent composition between two fsa |
| fm         | Computes the fault monitor of a fsa                 |
| diag       | Computes the diagnoser of a fsa                     |
| nfa2dfa    | Computes the equivalent dfa of a nfa                |
| supervisor | Computes the supervisor of a fsa                    |

## trimfsa

**Description:** This functions computes the trim of a FSA

**Usage:**  

```text
trimfsa input_fsa
```

**Example:**  

```text
trimfsa G2  
```  

## cc

**Description:** This functions computes the concurrent composition between two FSA

**Usage:**  

```text
cc output_fsa input1_fsa input2_fsa
```  

Optional arguments:
-v verbose output, this will print the steps of the algorithm

**Example:**  

```text
cc G2 G0 G1  
```  

## fm

**Description:** This functions computes the fault monitor of the given FSA

**Usage:**  

```text
fm output_fsa input_fsa
```  

**Example:**  

```text
fm G1 G0  
```  

## diag

**Description:** This function computes the diagnoser of a FSA

**Usage:**  

```text
diag output_fsa input_fsa
```  

Optional arguments:
-v verbose output, this will print the steps of the algorithm
**Example:**  

```text
diag G1 G0  
```  

## nfa2dfa

**Description:** This functions computes the equivalent DFA of the given NFA

**Usage:**  

```text
nfa2dfa output_fsa input_fsa  
```  

**Example:**  

```text
nfa2dfa G1 G0  
```  

## supervisor

**Description:** This functions computes the supervisor of an automaton G, given the specification automaton H

**Usage:**  

```text
supervisor output_fsa automaton_name specif_automaton_name  
```  

Optional arguments:
-v verbose output, this will print the steps of the algorithm
**Example:**  

```text
supervisor G1 G0 H  
```
