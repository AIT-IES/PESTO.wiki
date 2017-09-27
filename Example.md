### PESTO-example
As a simple example a **Batch script** that creates an output file will be **executed** on the clients. 
The **Batch script** has one input parameter, i.e. the output file name. 

The folder **PESTO-example** contains a file (_settings.json_) and a directory named _example-Resources_ containing the file _example.bat_.

_example.bat_ writes the _username_ and the _computername_ to a file named according to the first input argument:

_example.bat_:

    @echo off

    @echo PESTO - Example>>%1.txt
    @echo %username%>>%1.txt
    @echo %computername%>>%1.txt

    echo File %1.txt was written.

The file _settings.json_ specifies all parameters and tasks that are passed to **PESTO**:

_settings.json_:

    {
    "pesto-client_path": "C:\\",
    "clients":
     [
     "your_client1",
     "your_client2"
     ],
    "working directory": <working directory>,
    "resources directory": "example-Resources",
    "results directory": "example-Results",
    "shared drive": <network path>,
    "adminpassword": <password>,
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
     "xample.bat result12",
     "example.bat result13",
     "example.bat result14",
     "example.bat result15",
     "example.bat result16",
     "example.bat result17",
     "example.bat result18",
     "example.bat result19",
     "example.bat result20,
     ],
    "windows users": 1
    }

### Run example

To test your [[Installation|Installation]] of **PESTO** this **example** can be run by following these steps:

* **copy** _example-Resources_ to the **shared drive**
* **copy** _settings.json_ to the master 
* **change** the _clients_ in _settings.json_ to your **own Clients** ([[more information|Running-PESTO#input-parameters]])
* **change** _working directory_ to your working directory ([[more information|Running-PESTO#input-parameters]])
* **change** _pesto-client_path_ to the path **PESTO-client** was placed ([[more information|Running-PESTO#pesto-client_path]])
* **change** _shared drive_ to the network path of your shared drive ([[more information|Running-PESTO#shared-drive]])
* **change** _adminpassword_ to the password of your Administrator account ([[more information|Running-PESTO#administrator-password]])
* **RUN PESTO** from _Command Line_:

    python  [PESTO directory]\PESTO-master\master.py [.json file directory]\settings.json

When running **PESTO** for the **first time** you will be asked for the **Administrator password two times** (once for **PsExec** and once for **PsKill**).

If you want to run the _example_ with more Windows users, change _windows users_ in the _.json_ file to another number (# of clients * # of Windows users <= 20) ([[more information|Running-PESTO#shared-drive]])

If you run the _example_ with **one user per Computer**, you can try to execute it as another _user_. ([[more information|Running-PESTO#number-of-windows-users]])


### Results

If the example was succesful you will get a Directory _example-Results_ created on the shared drive. The contents of this Results Directory will be 18 files (_resultX.txt_), a file called _tasks_error_in_execution_ (it contains the two tasks _"exampl.bat result11"_ and _"xample.bat result12"_) and logfiles for all Clients and the Master. In the logfiles you can find information about the whole process, inclusive error messages. If the exemple was run with 20 Clients, the master logfile cant be copied to the shared drive -> it will be saved in the directory PESTO-master.

If the example wasnt successful, look up the procedure in the logfiles (the logfiles can be found in the _example-Results_ directory or if the connection to the shared drive didn't work, the logfiles will be found on the **Clients** -> _PESTO-Client\LOGFILES_). 

For more hints read [[Troubleshooting|Troubleshooting]]
