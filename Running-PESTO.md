## General Information

In this section you can read about how to use **PESTO**. If your computers wasn't initialized before, you can do that now, by following [[this description|Installation]]. 

**Parameters:**
* list of **Client computers**
* _working directory_
* _resources directory_
* _results directory_
* **shared drive**
* _Administrator password_
* _**TASKS**_
* _Path_ to **PESTO-Client**
* _System Variables_ (**optional**)
* _number of Windows users_ (**optional**)
* the first _port_ (**optional**)
* logging Level (**optional**)
* user who executes tasks (**optional**)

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
_.JSON_ files can be created by using a library, created for this pupose or by hand. If doing it "by hand", the file should be formatted like this:

    {
    "clients":
     [
     <list of Clients>
     ],
    "working directory": <path>,
    "resources directory": <path>,
    "results directory": <path>,
    "shared drive": <network path>,
    "adminpassword": <password>,
    "tasks":
     [
      <list of Tasks>
     ],
    "pesto-client_path": <path to PESTO-client>,
    "system variables":
    {
    <system variable 1>:
     [
     <new values>
     ],
     "system variable 2":
     [
     <new values>
     ]
    },
    "windows users": <number of Windows users>,
    "port": <first port>,
    "loglevel": <level>,
    "user":
    [
    <username>,
    <userpassword>
    ]
    }

**Keywords**:
* _clients_ -> list of Clients
* _working directory_ -> working directory of the Tasks
* _resources directory_ -> directory with all resources, needed by the Tasks
* _results directory_ -> directory, where the results will be copied
* _shared drive_ -> shared drive with the results and resources directories
* _adminpassword_ -> password to the Administrator accounts
* _tasks_ -> list of Tasks to be executed
* _pesto-client_path_ -> path to the PESTO-client directory on the Clients
* _system variables_ (optional) -> changes in the system variables, if needed
* _windows users_ (optional) -> number of Windows users per Computer
* _port_ (optional) -> first port to be used (50000 by default)
* _loglevel_ (optional) -> the level of the logging (INFO/DEBUG)
* _user_ (optional) -> username and Password of the user, who should execute the tasks (just in case of 1 Windows user per Computer)

## Input Parameters

### List of Clients

If the Client computer can be pinged by ist name, it can be used in this list instead of the IP-address.
The **list of Clients** must be written in the _Settings_ file, under the **keyword**:

    "clients":
     [
     "client1",
     "127.0.0.0"
     ]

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
* **results will be copied from Working Directory** to Results Directory

`"working directory": "C:\\WorkingDirectory"`

### Resources Directory

This directory has to be **placed on a shared drive** and it **contains all the files**, necessary to the simulation.

The **relative** path to the shared drive needs to be passed to PESTO. 

For example, if the Resources Directory:

    SHAREDDRIVE:\Resources

you need to pass:

    Resources          


`"resources directory": "Resources"`


### Results Directory

The Results Directory (just like the Resources Directory) **must be placed on the shared drive**. It doesnt need to exist, it can be created by **PESTO**.

The path to Results Directory must be passed relatively to shared drive (just like the Resources Directory)

All results will be copied here.

`"results directory": "Results"`

### Shared Drive

To transfer data between the Master and the Clients you need to use a **shared drive**. You can **pass** the shared drive to PESTO by using its **Network Path**. (for example: \\\\master-computer\\x)
On Windows, shared drives have a **limitation** in the number of connections (on Windows 7 its 20 connections), **every user** connected to the drive counts as **one connection** (so for example you can use 20 computers with 1 user or 5 computers with 4 users on Windows 7...)

The **Masters Administrator account** must have **full control over the shared drive** 

It is possible to check and close the connections of the shared drive from the Master:

* right click on _Computer -> Manage -> Shared Folders -> Sessions_

![](https://github.com/AIT-IES/PESTO/blob/master/doc/img/sharecheck.PNG)

PESTO **creates** connections and **deletes** them after finishing the Simulation.

`"shared drive": "\\\\master-computer\\x"`

### Administrator Password

To be able to **connect to shared drive** and to have the proper **rights** on the Clients, the **Administrator password** must be passed.

`"adminpassword": "password"`

### TASKS

* The **tasks** must have an executable form -> `<file to be executed> <arguments>`
* **PESTO** will append the _working directory_ to the task -> `working directory\file to be executed <arguments>`
* the **task** will be executed in the _working directory_ -> all result file should be created here
* new files from the _working directory_ will be copied to the _results directory_

_Tasks_:

    "tasks":
     [
     "simulation arg1",
     "simulation arg2",
     "simulation arg3",
     "simulation arg4"
     ]


All result files must have a different name -> files with the same name overwrite each other

### PESTO-Client_path

The directory **PESTO-client** must be placed on all clients on the same path. 

The **parameter** _pesto-client_path_ must be the path to **PESTO-client**.

The backslashes are important!

`"pesto-client_path": "C:\\"`


### System variables

It is possible to make changes in the **system variables** locally. You can **add new system variables** or **append a new value to an existing variable**

Under the **keyword** _system variables_ in the _.json_file you can add a new dictionary with the **system variables**:

    "system variables":
    {
    "path":
     [
     "path1",
     "path2"
     ],
     "abc":
     [
     "xyz",
     "ijk"
     ]
    }

_path1_ and _path2_ will be added to the **system variable** _PATH_.

A new **system variable** _abc_ will be created, the values _xyz_ and _ijk_ will be added to it.

The _value_ of a **System Variable** is always a **LIST**. 

`"keyword":["value"]` creates a new System Variable _keyword_ with the value _value_.

`"keyword":"value"` creates a new System Variable _keyword_ with the values: _v, a, l, u_ and _e_.

### Number of Windows Users

**Optional parameter** (1 by default). It is the number of users per computer.

`"windows users": 3 `

### Port

**Optional parameter** (50000 by default). It is the first port to be used. (all ports will be used between _Port_ and _Port + number of computers * number of users/Computer_ - 1)

`"port": 30000`


### Logging level

**Optional Parameter**

* _loglevel_ = _debug_, all Information about the simulation will be written in the logfiles.
* _loglevel_ = _info_, Information written in the logfiles:
    * _errors_ and _warnings_ 
    * _successful_ connection
    * _received task_ and _return value_

`"loglevel": "debug"`

### User

**Optional Parameter**

In case of **one Windows user** per Computer, it is possible to execute the tasks as a **selected user**.
If there is a keyword, _user_ in the _.JSON_ file, with the **two elements**, _username_ and _userpassword_, the tasks will be executed as this user. The only restriction is that, that the output wont be streamed to the screen, it will be just written in the logfiles. The _user_ must exist on all Computers.

    "user":
    [
    "user",
    "password"
    ]
