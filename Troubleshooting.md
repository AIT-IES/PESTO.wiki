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
- possible with less then 20 Clients that the Connection Limit of the shared drive was reached -> Close by Hand

### Cant see Simulation Output
- on more Windows user or with a specified user ist normal -> written in the logfiles
- with the Administrator -> the Simulation is buffered by itself

### Cant run Simulation -> new license Errors
- it is ran by the Administrator account by Default (in 1 user mode)
- to the Administrator account u dont have licenses
- u can get licenses to the admin account
- u can specifie an other user with licenses -> more info....

### Writes Server started
- cant connect to all Clients (untill then)
- connecting to Clients has 60 sec timeout for all Clients. 
- after 60 sec u can see the logfiles with the possible Errors.
- if no logfile from Clients( some Clients) -> psexec or connecting to shared drive failed
- if shared drive Connection failed u can check on the Client -> PESTO-Client\ LOGFILES
- if psexec failed -> nothing happened on the Client





