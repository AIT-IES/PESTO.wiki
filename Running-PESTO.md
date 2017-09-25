## General Information

In this section you can read about how to use **PESTO**. If your computers wasn't initialized before, you can do that now, by following [[this description|Installation]]. 

**Parameters:**
* list of **Client computers**
* _working directory_
* _resources directory_
* _results directory_
* **shared drive**
* _**TASKS**_
* _Administrator password_
* _Path_ to **PESTO-Client**
* _number of Windows users_ (**optional**)
* the first _port_ (**optional**)

_.JSON_ files can be created by using a library, created for this pupose or by hand. If doing it "by hand", the file should be formatted like this:

    {
    "pesto-client_path": "C:\\",
    "clients":
     [
     "bence-client1"
     ],
    "working directory": "C:\\WorkingDirectory",
    "resources directory": "Resources",
    "results directory": "Results",
    "shared drive": "\\\\bence-master\\x",
    "adminpassword": "password",
    "tasks":
     [
     "newtest C:\\WorkingDirectory 4000 q testfile.txt",
     "newtest C:\\WorkingDirectory 4000 w testfile.txt",
     "newtest C:\\WorkingDirectory 3400 e testfile.txt",
     "newtest C:\\WorkingDirectory 4000 r testfile.txt",
     "newtest C:\\WorkingDirectory 3000 t testfile.txt",
     "newtest C:\\WorkingDirectory 3000 i testfile.txt",
     "newtest C:\\WorkingDirectory 3000 a testfile.txt",
     "newtest C:\\WorkingDirectory 3000 s testfile.txt",
     "newtest C:\\WorkingDirectory 3000 d testfile.txt",
     "newtest C:\\WorkingDirectory 3000 o testfile.txt"
     ],
    "system variables":
    {
    "path":
     [
     "C:\\TEST\\newTest\\bin\\Debug",
     "C:\\TEST"
     ],
     "abc":
     [
     "xyz",
     "ijk"
     ]
    },
    "windows users": "1",
    "port": "50000"
    }

## Running PESTO

**PESTO** accepts as argument a simple _.json_ file with the **Parameters** listed before.
To be able to run **PESTO**, following steps need to be prepared:

* [[Installation|Installation]]
* **Parameters** must be defined in a _.json_ file
* **Resources Directory** must be created
* **all files** needed by the _TASKS_ must be copied to the _Resources Directory_ 

**PESTO** can be executed from a _Command Line_ (or from any scripts).


    python ..\PESTO-master\master.py <settings -> path of the .json file>

Click [[here|Example]] for an example.

## Settings file

Every parameter must be written in a _.json_file, in the form of a **python dictionary**, under a **predefined keyword**.

**Keywords**:
* _clients_ -> list of Clients
* _working directory_ -> working directory of the Tasks
* _resources directory_ -> directory with all resources, needed by the Tasks
* _results directory_ -> directory, where the results will be copied
* _shared drive_ -> shared drive with the results and resources directories
* _adminpassword_ -> password to the Administrator accounts
* _tasks_ -> list of Tasks to be executed
* _system variables_ (optional) -> changes in the system variables, if needed
* _windows users_ (optional) -> number of Windows users per Computer
* _port_ (optional) -> first port to be used (50000 by default)
* _pesto-client_path_ -> path to the PESTO-client directory on the Clients 

## Input Parameters

### List of Clients

If the Client computer can be pinged by ist name, it can be used in this list instead of the IP-address.
The **list of Clients** must be written in the _Settings_ file, under the **keyword**:

_**clients**_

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

The working directory must be a **path on the Clients**. If it doesnt exist, it will be created (and after finishing the simulation, it will be deleted(if possible)). This is the _"current working directory"_ of the simulation.

In case of running a simulation with more Windows users, all users will have an **own working Directory** -> Working Directory\MyUserX (X is for the number of the user). (Working Directory must be **accessible for all** users)

If the task contains the working directory ->

    scriptToRun ... ... ... pathofWorkingDirectory ... ...

In case of more users the task will be changed (**by PESTO**) to ->

    scriptToRun ... ... ... pathofWorkingDirectory\MyUserX ... ...

The purpose of the working directory shortly:

* resources from Resources Directory will be **copied to Working Directory**
* **running simulation _in_ Working Directory**
* **copy results from Working Directory** to Results Directory


### Resources Directory

This directory has to be **placed on a shared drive** and it **contains all the files**, necessary to the simulation.

The relative path to the shared drive needs to be passed to PESTO. 

For example, if the Resources Directory:

    SHAREDDRIVE:\Resources

you need to pass:

    Resources          

or

    \Resources

#### JSON file

It is possible **making changes in the System Variables**, you can do that by placing a json file in the Resources Directory. 
The json file must be named PESTO.json.

_PESTO.json_:

    {
    "PATH":
     [
     "C:\\somepath"
     ],
    "abc":
     [
     "xyz",
     "ijk"
     ]
    } 

_PATH_ and _abc_ are the System Variables, the others (_"C:\\somepath"_, _"xyz"_ and _"ijk"_), the new contents. (if the Variable exists, the new content will be appended to it, if it doesnt, it will be created)


### Results Directory

The Results Directory (just like the Resources Directory) **must be placed on the shared drive**. It doesnt need to exist, it will be created if it doesnt. (creating before running PESTO is recommended)

The path to Results Directory must be passed relatively to shared drive (just like the Resources Directory)

At the end of the simulation all the results and all the logfiles will be copied to this directory.

### Shared Drive

To transfer data between the Master and the Clients you need to use a **shared drive**. You can **pass** the **shared drive to PESTO by using its Network Path**. 
On Windows, shared drives have a **limitation** of the number of connections (on Windows 7 its 20 connections), **every user** connected to the drive counts as **one connection** (so for example you can use 20 computers with 1 user or 5 computers with 4 users on Windows 7...)

The **Masters Administrator account** must have **full control over the shared drive** 

It is possible to check and close the connections of the shared drive from the Master:

right click on _Computer -> Manage -> Shared Folders -> Sessions_

PESTO creates connections and deletes them after finishing the Simulation.


### Administrator Password

To be able to **connect to shared drive** and to have the proper **rights** on the Clients, the **Administrator password** must be passed.

### Number of Windows Users

**Optional parameter** (1 by default). It is the number of users per computer. 

### Port

**Oprional parameter** (50000 by default). It is the first port to be used. (all ports will be used between _Port_ and _Port + number of computers * number of users/Computer_ - 1)
