### PESTO-example
As a simple example, we can **execute** tasks on the Clients, calling a **Batch file**. 
The **Batch file** has one parameter, the output file name.

The folder **PESTO-example** contains two files (_tasks.json_ and _clients.json_) and a directory (_example-Resources_, with _example.bat_ and _PESTO.json_)

_clients.json_:

    {
    "clients":
     [
     "client1",
     "client2"
     ]
    }

_client1_, _client2_ are the Client computers names. You must **change them** to your computers.

_tasks.json_:

    {
    "tasks":
     [
     "example.bat result1",
     "example.bat result2",
     "example.bat result3",
     "example.bat result4",
     "example.bat result5",
     "example.bat result6",
     "example.bat result7",
     "example.bat result8",
     "example.bat result9",
     "example.bat result10",
     "exampl.bat result11",
     "xample.bat result12" 
     ]
    }

In this file you can find the tasks. All task has the same format, calls _example.bat_ and has the parameter for the name of the output file. (the last two have mistakes)

_PESTO.json_ is a jsonfile to change _System Variables_. In this case, we dont need it, but you can run a test with and without it, to see the differences (if there is a json file, you can read about the changes in the logfiles, if there is no json file, the logfiles tell that no _System Variables_ were changed)

_example.bat_:

    @echo off

    @echo PESTO - Example>%1.txt
    @echo %username%>>%1.txt
    @echo %computername%>>%1.txt

    echo File, %1.txt was written.

The _Batch file_ writes the _username_ and the _computername_ to a file, named from the parameter.

### Run example

If the [[Installation|Installation]] of **PESTO** was successful, you can try the **example**.

* **Copy** _example-Resources_ to the **shared drive** (with or without PESTO.json)
* **Copy** _clients.json_ and _tasks.json_ to the master (accessible for PESTO)
* **Change** the clients in _clients.json_ to your **own Clients** (dont change anything in _tasks.json_)
* you can create a **Result Directory** on the shared drive (not necessary, if not, it will be created automatically)
* **RUN PESTO** from _Command Line_:

(Working Directory will be created if it doesnt exist and will be deleted if can be..)

#### One Windows user per Computer
    python ..\PESTO-master\master.py ..\clients.json <path to Working Directory on Client> example-Resources example-Results \\shared\drive ..\tasks.json <administrator Password>

#### More Windows users per Computer
    python ..\PESTO-master\master.py ..\clients.json <path to Working Directory on Client> example-Resources example-Results \\shared\drive ..\tasks.json <administrator Password> 3

### Results

If the example was succesful you will get a Directory _example-Results_ created on the shared drive. The contents of this Results Directory will be 10 files (_resultX.txt_), a file called _tasks_error_in_execution_ (it contains the two tasks _"exampl.bat result11"_ and _"xample.bat result12"_) and logfiles for all Clients and the Master.

If the example wasnt successful, you can find **logfiles** in the **Results Directory** (or if the connection to the shared drive didn't work, the logfiles will be found on the **Clients** -> _PESTO-Client\LOGFILES_). 
With the information written in the logfiles and to the output of PESTO, it should be possible to find the error.

For more hints read [[Troubleshooting|Troubleshooting]]
