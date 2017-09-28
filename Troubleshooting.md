## General

In this Section you can read about some possible errors and how to deal with them.  
For General Information about installing or running **PESTO** see Sections [[Installation|Installation]] and [[Running PESTO|Running PESTO]].

To get more information about the process, change _loglevel_ to _debug_. ([[more Information|Running-PESTO#logging-level]])

### Settings file false formatted
In case of a false formatted _.json_ file, you get the error message above and for help, a line with the type and place of the format-error. (For example: `Expecting ',' delimiter: line 40 column 1 (char 841)`)
#### Hints:
* use a predefined library to create _.json_ files (like the _json_ library in **python**)

### No keyword found {keyword}
In case of a missing (**not optional**) keyword from the _.json_ file, **PESTO** stops running with the message above.
#### Hints:
* check maybe spelled incorrectly
* all keywords are lower-case
* read [[Running PESTO / Input Parameters|Running-PESTO#input-parameters]]

### Resources directory {resources directory} cant be found
After reading the settings, **PESTO** combines _shared drive_ and _resources directory_ to get the absolute path of _resources directory_, for example `\\master-computer\x\Resources`. Getting the error message below, can mean a problem with the _shared drive_ or with the _resources directory_.
#### Hints:
* check .json file for misspelling
* check connection to shared drive
* check resources directory

### PsKill window wont close, and writes -> Connecting to "computer-name"...
**PESTO** checks computers on the _client list_ by **pinging**. A **Vitual Machine** on a cluster can be pinged (with return value 0) even if its **shut down**.

PsKill has no timeout setting, it waits until the master program runs.(PsExec has 30 sec timeout, if no connection built in 30 sec it closes)
#### Hints:
* check computer name or ip 
* ping computer (if PsExec and PsKill starts, the computer can be pinged successfull (return value 0), but the ping maybe shows a message like: Reques timed out. or Destination host unreachable.  
* check [[Installation / Firewall Settings|Installation#step-v-firewall-settings]]
* check if Administrator account is activated on the Client  

### Computer: {computer-name} cant be pinged.
**PESTO** checks all computers from the _client list_ by **pinging**.
#### Hints:
* check clients Name
* computername != VM-Name -> use the computers name, not the VM-name on the cluster
* check if machine is  shut down

### Error executing PsExec
Cant start PsExec (probably PsKill neither). Writes the error message above.
#### Hints:
* check if Administrator account is activated ([[more information|Installation#step-iii-activating-the-administrator-account]])
* check if directory PsTools is added to the System PATH

### PsExec window jumps up and desappears
PsExec can be started, but some error occurs while executing PESTO-Client.
#### Hints: 
* check _pesto-client_path_ (and if its really placed there on all machines) ([[more Information|Running-PESTO#pesto-client_path]])

### Timeout while connecting to clients
**PESTO** connects to the Clients in a special order. If it cant connect to one of the clients, the Simulation wont be started. There are several possible reasons for this error. The most probably is, that the shared drive limit was reached.
#### Hints:
* check at _Computer (right click) -> manage -> Shared Folders -> Sessions_ 
* check logfiles for other possible reasons 

### Cant run Simulation -> license errors
If you get an error from inside of your Simulation, that some license files are missing, its because **PESTO** executes the Simulation on the Clients as the Administrator account (in one Windows user mode). 
#### Hints: 
- add license files to the Administrator account
- you can specify an other user with licenses, to execute the Simulation ([[more Information|Running-PESTO#user]]) 

### Only one usage of each socket address (protocol/network address/port) is normally permitted
If an other program uses the same port on the Clients as **PESTO**, you get a similar error message as above. 
#### Hints:
* check programs on Client using ports
* if ist just a PESTO-Instance opened before, close it by hand (PsKill couldnt close it somehow..) 
- choose other port-range -> [[Running PESTO / Port|Running PESTO#port]]

### Return value of the Simulation: 100 
In case, the return value of a simulation is not 0, the task will be written in a file called _tasks_error_in_execution_ in the _results directory_. If the return value is 100, the error occured in **PESTO-client\Instance\runSimulation.py**.

Possible reasons:
* workingdir couldnt be cleaned after the Simulation
* results couldnt be copied to the _results directory_
* error in execution (most probable)

#### Hints:
* check _working directory_ (maybe not accessible)
* check task (misspelling, existence of executable)

### Return value of the Simulation not 0
In case, the return value of a simulation is not 0, the task will be written in a file called _tasks_error_in_execution_ in the _results directory_. If the return value is 100, see section before.

If the return value is not 0 and neither 100, the error occurred in the task inside.
#### Hints:
* try to execute the task from a command line (in the _working directory_) by hand. 

### Error occurred by System Variables
**PESTO** doesnt have a checking mechanism for the System Variables. If the System Variable exists, the new value will be appended, if ist not, it will be created with the values.
#### Hints:
* check misspelling
* System Variable **values** are always in a **LIST** -> `"keyword": ["value"]` ([[more Information|Running PESTO#system-variables]])

