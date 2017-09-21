## General Information

In this section you can learn about using **PESTO**. If your computers wasn't initialized before, you can do that now, by reading [[this description|Installation]]. 

**Parameters:**
* list of **Client computers**
* _working directory_
* _resources directory_
* _results directory_
* **shared drive**
* _**TASKS**_
* _password_
* _number of Windows users_ (**optional**)
* the first _port_ (**optional**)


In the following, all parameters will be described.

## Input Parameters

### List of Clients

If the Client computer can be pinged by ist name, it can be used in this list instead of the IP-address.
The **list of Clients** must be in a **json file**, formatted like this:

    {
    "clients":
     [
     "client1",
     "127.0.0.0"
     ]
    }

This is a short example for two Clients, _"client1"_ and _"127.0.0.0"_. The keyword _"clients"_ can be anything, you can even use more keywords:

    {
    "client1":
     [
     "client1"
     ],
    "client2":
     [
     "127.0.0.0"
     ]
    }

It has the same effect as before.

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

PATH and abc are the System Variables the other lines the new contents (if the Variable exists, the new content will be appended to it, if it doesnt exists it will be created)


### Results Directory

The Results Directory (just like the Resources Directory) must be placed on the shared drive. It doesnt need to exist, it will be created if it doesnt. (i recommend to create it before starting a simulation.. if two Clients check in the same time if it exists and its not, the two client will try both to create it -> eror will occur for one of them)

The path to Results Directory must be passed relative to shared drive (just like the Resources Directory)

At the end of the simulation all the results and all the logfiles (one from each Client and one from the Master) will be copied to this directory.

### Shared Drive

To transfer data between the Master and the Clients you need to use a shared drive. All shared drives have a Network Path (something like this: \\computername\letter). You can pass your shared drive to PESTO by using this Network Path. 
On Windows, shared drives have a limitation in the number of connections (on Windows 7 its 20 connections), every user connected to the drive counts as a connection (so for example you can use 20 computers with 1 user or 5 computers with 4 users...)

The shared drive should be owned by the Master (it checks if the Resources Directory exists)

U can check and close the connections of your shared drive from the machine, where it was created:

right click on Computer -> Manage -> Shared Folders -> Sessions

PESTO creates connections and deletes them at the end.

(if you use PESTO with 20 Clients, the Master wont be able to copy its logfile to the Results Directory on the shared drive -> reached Limit, the logfile will be saved to the PESTO-master folder with the current time unformatted (logfile_mastertime.time()))

#### Username and Password to the Shared Drive

To be able to connect to the shared drive you must know the username and the password of the user, who created it.

### Administrator Password

To have the proper rights on the Client machines you need to know and pass the password for the Administrator account. (this means that all the Clients must have the same password for the Administrator)

The Masters Administrator password will be asked once (at the very first start) -> master.py calls runas /savecred...
/savecred means that the password will be remembered for further use.

### Number of Windows Users

Optional parameter (1 by default). It gives the number of users pro computer. (not for all of the simulations can be used this mode)

### Port

Oprional parameter (50000 by default). It is the first port to be used. (all ports will be used between Port and Port + number of computers * number of users/computer)

## Running PESTO