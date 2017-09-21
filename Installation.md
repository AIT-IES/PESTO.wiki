## General Information
**PESTO** is a tool to execute tasks parallel on different computers,under **Windows**. (tested on Windows 7)
It was written in [python](https://www.python.org/) and uses [PsTools](https://technet.microsoft.com/de-de/sysinternals/pstools.aspx) to send tasks between computers. 

Installing **PESTO**:
* **Step I:** install **python3** for all users and add it to the **System PATH**
* **Step II:** download **PsTools** to all of your computers and add it to the **SystemPATH**
* **Step III:** activate the **Administrator account** for all of your computers
* **Step IV:** change all **Administrator passwords** to a common one
* **Step V:** **Firewall** settings
* **Step VI:** copy **PESTO** to the computers
* **Step VII:** **shared drive** settings
* **Step VIII** (optional) **:** test **PsExec** 

Steps **III, IV** and **V** can be performed automated by **running** _**PESTO**\initialization.bat_ **as administrator** on all computers.
 
## Step I: Installing Python
To run **PESTO**, **python3** needs to be installed on all of your computers.
You can download the latest version of **python** [here](https://www.python.org/downloads/windows/).

After downloading it, run the installer and tag: _Add Python 3.X to PATH_

da kommt ein Bild

click: _Customize Installation_ and tag _install for all users_

noch ein Bild 

und noch ein

## Step II: Installing PsExec

If **PESTO** will be used with **more** Windows users on a computer, **PsExec** must be "installed" on all computers. In case of just **one** Windows user, installing **PsExec** just on the **Master** is enough.

**PsTools** can be downloaded [here](https://technet.microsoft.com/de-de/sysinternals/bb897553.aspx).
After **PsTools** was downloaded, **PsExec** must be installed on the computer. That means its path needs to be added to the **System PATH**.

(For example you copy the folder **PsTools** to _C:\_ and add the path _C:\PsTools_ to **System PATH**. (pstools doesnt need to be copied to C:\ , but its path should be accessible for all users))

### Add path to System PATH

_Control Panel -> System and Security -> System -> Advanced System Settings -> Environment Variables..._

bilder...

From _System Variables_ choose _Path_ and click on _edit_.

bilder..

Append the following to the _Variable value_:

    ;pathtoPsTools

## Step III: Activating the Administrator account
**PsExec** executes commands remotely as **THE Administrator**. On the Master you need the Administrator account activated because **PsExec** needs to be ran as **Administrator**. (there are differences between a user with administrator rights and the Administrator, if you run a command line as administrator and call psexec for remote execution it wont work in some cases, but if you run a simple command line (as any user) and call psexec with the 'runas /user:administrator' it will work, because the runas command calls the Administrator account)  

On the Clients you need the Administrator account to let PsExec execute commands as Administrator. (creating Windows users needs Administrator rights..)

### Check Administrator account

If the **Administrator account** is **activated**, you can check it from the _Control Panel( -> User Accounts and Family Safety -> User Accounts -> manage another account)_ or by typing the following line to the _Command Line_:
     
    net user Administrator

2 Bilder (control Panel und command line)

### Activate Administrator account

To activate the Administrator account type in the _Command Line_ (**ran as Administrator**):

    net user Administrator /active:yes

## Step IV: Change Password for Administrator

The **Administrator account** needs to be password protected, so if it is activated you should change the password to be sure of it.
**All of the computers** must have the **same password**. There are more ways to change the **password**, for example from the _Control Panel_ or from the _Command Line_.

### Change Password from the Control Panel

_Control Panel -> User Accounts and Family Safety -> User Accounts -> manage another account_ 

Choose _Administrator_ from the list of users and click on _Change the password_.

### Change Password from Command Line

You have two options from a _Command Line_ (**ran as Administrator**):

    net user adminitrator <password>

This way you can change a password simple in one line.
The other option is to type:

    net user administrator *

If you do so, you can type the password **hidden** (and the command line will ask for a **confirmation**).

## Step V: Firewall settings

This step must be performed on **all of the Clients**, but **not** necessery for the **Master**.

To make a **connection** with **PsExec** possible, the _File and Printer Sharing_ and the _Remote Service Management_ must be **enabled on all Clients Firewall**. (without enabling Remote Service Management PsExec could work, but the time, building up a connection, would arise to 10 - 30 sec) 

### Change Firewall Settings from Control Panel

You can open the advanced settings of the Firewall by:

_Control Panel -> System and Security -> Windows Firewall -> Advanced settings_

In the _Advanced Settings -> Inbound Rules_ you can enable all the rules from the groups _File and Printer Sharing_ and _Remote Service Management_ by **clicking** on them and _Enable Rule_ (on the right side)

BILD

### Change Firewall Settings from Command Line

To do the same, type the following (for each group) in the _Command Line_ (**ran as Administrator**):

    Netsh advfirewall firewall set rule group="Remote Service Management" new enable=yes

    Netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=yes

## Step VI: Copy PESTO to the computers

**PESTO** contains the folders **PESTO-master** and **PESTO-client**. The folder **PESTO-client** must be copied to all the **Clients**, placed on the _C:\_ Directory -> _C:\PESTO-client_. (The master computer must know the path to the client to execute it.)

Bild (C:\ mit client)

The folder **PESTO-master** should be placed on the **Master** computer. The path of **PESTO-master** is not important, it can be copied anywhere.

## Step VII: Shared drive settings

The **Administrator account** on the master must have **full control over the shared drive** 
*  doesn't need to pass username and password of an owner of the shared drive
* the **password** for the **Administrator account** must be passed anyway 
* (all Administrator accounts must have the same password) 

To add the **Administrator account full control over the shared drive**:

_Computer -> Shared drive_ 

## Step VIII (optional): Test PsExec

If you were following these steps carefully, your computers should be able to **execute commands remotely** with **PsExec** on the Clients.

To **test** your computers, you can find folders named **client-test** and **master-test** in **PESTO-test**. In the Clients test folder, there is just a python file test.py, that will be executed by PsExec.**Copy** _client-test_ to the Clients _C:\_ directory. In the Masters test folder you can find a textfile called _clients.txt_ and a batch file called _test.bat_. **Copy** _master-test_ to the Master (anywhere).

**Open** the file _client.txt_ and **write** your machine names or IP adresses in it (enter separated):

bild..

If client.txt was saved you can run the test by **double-click** on _test.bat_. At the first start it will ask for your Administrator password (on the master Computer). If everything works fine 2 windows should appear. One for the execution and one for the Clients (you can see the output on the picture below, by pressing enter you can see all Clients from your clients.txt list)

bild...

If the test was successful you should get the output for all Clients:

    \\machine-name or IP:

    Executed test.py on machin-name or IP

If PsExec can't find your host:

    \\machine-name or IP:
    Couldn't Access machine-name or IP:..

If the test wasn't successful you should check if all the steps were done correctly. If you can't find the mistake, you should try the test again, with **the Firewall shut down**.

In case of a successful test, you should read further [[how to run PESTO|Running PESTO]]