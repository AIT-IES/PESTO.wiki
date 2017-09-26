- shared drive Limit

- buffering Simulation

- license
##Possible Errors and Solutions
- loglevel -> debug

### Settings file false formatted
- line and column

### No keyword found <keyword>
- not optional keywords, check .json file

### Resources directory < _resources directory_ > cant be found
- check Connection to shared drive
- check resourcesdir

### PsKill window wont close and writes -> Connecting to <computer-name>...
- Computer can be pinged but no Connection with pstools possible. 
- check maybe VM is shut down (it can be pinged with return value 0 but ist unreachable)
- check Installation steps (Firewall Settings)

### Computer: <computer-name> cant be pinged.
-check Clients name, computername != vm-name !!!!!!!!!!

### PsKill and PsExec window jumps up and desappears
- check pesto-client_path (and if ist really correct on all machines)

### Connected to some Clients but not to all
- check at Computer -> manage -> shared drive sessions





