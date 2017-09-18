## General Information

In this section you can learn about using PESTO. If your computers wasn't initialized before, you can do that now by using this [[description|Installation]]. 

To execute a simulation parallel on more computers using PESTO you need to pass several arguments to the program.
There needs to be a list with all your Clients, three directories (one for resources, for results and for a working directory), a shared drive and a list of tasks.

In the following i will describe all the parameters of PESTO and after that, i will show the way to run it.

## Input Parameters

### List of Clients

The list of Clients must be a file with the names or the ip adresses of the client computers. The file format can be anything what can be read by:

    file = open(clientsfile,'r')
    Clients = file.readlines()

The simplest would be a txt file. 

The client names(or IP adresses) always should be written in new lines in the file without any Separation (coma or sg. like that)

bilddd

### Working Directory

The working directory must be a path on the Clients. If it doesnt exists it will be created (and at the end of the simulation it will be deleted if its possible). This is the directory in which the simulation will run.

In case of running a simulation on more Windows users, all users will have an own working directory -> Working Directory\MyUserX (X is for the number of the user). 

If the working directory must be given in the task somehow ->

    scriptToRun ... ... ... pathofWorkingDirectory ... ...

In case of more users the task will be changed automated to ->

    scriptToRun ... ... ... pathofWorkingDirectory\MyUserX ... ...

The purpose of the working directory shortly:

* resources from Resources Directory will be copied to Working Directory
* running simulation in Working Directory
* copy results from Working Directory to Results Directory

some examples for passing the Working Directory:

    C:\WorkingDirectory

Correct for one and for more Windows users too. (C:\ reachable for all)

    R:\

Correct for all cases if R:\ is reachable. (an error will occur that Working Directory cant be deleted but its not really a Problem (the Containment will be deleted))

    C:\users\User1\workingdir....

Not correct for more users -> just User1 can reach it!

### Resources Directory

This directory has to be on a shared drive and it contains all the files necessary to the simulation.

The relative path to the shared drive needs to be passed to the program. 

For example if the Resources Directory is:

    X:\Resources

you need to pass:

    Resources          

or

    \Resources

#### JSON file

If u need to make changes to the System Variables, you can do that by placing a json file in the Resources Directory. 
The json file must have the name data.json and has to have the form:

BILD

PATH and abc are the System Variables the other lines the contents (if the Variable exists, the new Content will be appended to it, if it doesnt exists it will be created)