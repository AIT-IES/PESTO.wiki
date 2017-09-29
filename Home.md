Welcome to the PESTO wiki!

# About
PESTO - Parallel Execution Simulation Tool - was developed at AIT-IES with the purpose of **executing simulations in parallel** distributed on multiple computers coordinated through one main computer (in the following refered to as master).

**PESTO** was written in [**Python 3**](https://www.python.org/download/releases/3.0/) for **Windows** and uses [**PsExec**](https://docs.microsoft.com/en-us/sysinternals/downloads/psexec) (and [**PsKill**](https://docs.microsoft.com/en-us/sysinternals/downloads/pskill)) from [**PsTools**](https://docs.microsoft.com/en-us/sysinternals/downloads/pstools)

**PsTools** has to be ran by the Administrator account, not only an user with administrator rights but the actual Administrator account. The Administrator account must therefore be activated and access to it is a main requirement to run **PESTO**.

Loading resources and saving results happens through a shared drive. The client computers will be connected to this shared drive by **PESTO**.

# Installation
Installing **PESTO** on your machine involves the following steps:
* **Python 3** must be installed and added to the Windows PATH
* **PsExec** must be installed
* the **Administrator account** must be activated
* all computers must have the same **Administrator password**
* changing Windows **Firewall** settings 
* **PESTO** must be copied to the computers
* a **shared drive** has to be prepared

A complete description of these steps can be found in Section [[Installation|Installation]].

# Example

After succesfully following these steps it is highly recommended to test your installation of **PESTO** with a simple example as described in Section [[Example|Example]]. This example executes a _batch file_ on the clients that emulates a simulation run (including the output of files).

# Running PESTO

After **PESTO** was installed on all computers and tested with the above example, there are just few more steps to run it:

* create a _resources directory_ with all the resources needed to run your tasks
* prepare the list of _tasks_ that have to be run in parallel
* write **all parameter settings and tasks** to a _.json_ file which forms the single input for **PESTO**:
    * _clients_ 
    * _working directory_
    * _resources directory_
    * _results directory_
    * _shared drive_ 
    * _adminpassword_
    * _tasks_ 
    * _system variables_ (optional)
    * _windows users_ (optional) 
    * _port_ (optional) 
    * _pesto-client_path_
    * _loglevel_ (optional)
    * _user_ (optional)

After the _.json_ file was created and the resource directory is prepared **PESTO** can be run with the following command:
    
    python [PESTO directory]\PESTO-master\master.py [.json file directory]\<settingsfilename>.json

A complete description of how to run PESTO can be found [[here|Running PESTO]].

# Using PESTO with GUI

**PESTO** can be executed by "**double-clicking**" on **PESTO.exe** and the simulations can be started from a **GUI**. For more Information, see Section [[Using PESTO with GUI|Using PESTO with GUI]]

# Troubleshooting

Multiple possible errors might occur while running **PESTO**. We were trying to collect some/most of them and tried to indicate possible [[solutions|Troubleshooting]]. 
