## General Information
PESTO is a tool to execute tasks parallel on different computers, which are running Windows. (tested on Windows 7)
It was written in [python](https://www.python.org/) and uses [PsTools](https://technet.microsoft.com/de-de/sysinternals/pstools.aspx) to send tasks between computers. 

PsExec (from PsTools) needs specific permissions on the firewall to be able to execute tasks remotely. If the connection through PsExec doesn't work with the here specified settings, you can shut down the firewall for try (not recommended).

There are some steps to initialize the computers. These steps must be done once (before the very first start of PESTO).

Some steps: 
* Activating Administrator account,
*  Changing Administrator Password,
*  Firewall Settings

can be done automated by running the batch file initialization.bat (can be found in both folders master and client) as Administrator.
 
## Installing Python
To run PESTO, python 3 needs to be installed on all of your computers.
You can download the latest version of python form [here](https://www.python.org/downloads/windows/).

After downloading it, run the installer and choose: Add Python 3.X to PATH

da kommt ein Bild

choose: Customize Installation and install for all users:

noch ein Bild 

und noch ein

## Activating the Administrator account
PsExec executes commands remotely as THE Administrator. On the Master you need the Administrator account because PsExec needs to be ran as Administrator. (there are differences between a user with administrator rights and the Administrator, if you run a command line as administrator and call psexec for remote execution it wont work, but if you run a simple command line (as any user) and call psexec with the 'runas /user:administrator' it will work because the runas command calls the Administrator account)  

On the Clients you need the Administrator account to let psexec execute commands as administrator and to have the proper rights.

### Check Administrator account

If the Administrator account is activated, you can check it from the Control Panel( -> User Accounts and Family Safety -> User Accounts -> manage another account) or by typing the line to the command line:
     
    net user Administrator

2 Bilder (control Panel und command line)

### Activate Administrator account

To activate the Administrator account type in the command line (ran as Administrator):

    net user Administrator /active:yes

## Change Password for Administrator

The Administrator account needs to be password protected, so if it is activated you should change the password to be sure of it.
All of the Client Computers must have the same Password, the Master can have a different one. There are more ways to change the Password for example from the Control Panel or from a command line.

### Change Password from the Control Panel

Control Panel -> User Accounts and Family Safety -> User Accounts -> manage another account 

Choose Administrator from the list of users and click on Change the Password.

### Change Password from Command Line

You have two options from a command line (ran as administrator):

    net user adminitrator <password>

This way you can change a Password simple in one line.
The other option is to type:

    net user administrator *

If you do so, you can type the password hidden (and the command line will ask for a confirmation).

## Settings on the Firewall

This step must be done with the Clients but not necessery for the Master.

To make a connection with PsExec possible, the File and Printer Sharing and the Remote Service Management must be enabled on all Clients Firewall. (without enabling Remote Service Management PsExec could work, but the time building up a Connection, would arise to 10 - 30 sec) 

### Change Firewall Settings from Control Panel

You can open the advanced settings of the Firewall by:

Control Panel -> System and Security -> Windows Firewall -> Advanced settings

In the Advanced Settings -> Inbound Rules you can enable all the rules from the groups File and Printer Sharing and Remote Service Management by clicking on them and Enable Rule (on the right side)

BILD

### Change Firewall Settings from Command Line

To do the same, type the following (for each group) in the command line (ran as administrator):

    Netsh advfirewall firewall set rule group="Remote Service Management" new enable=yes

    Netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=yes
