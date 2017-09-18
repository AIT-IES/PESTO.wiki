## General Information
PESTO is a tool to execute tasks parallel on different computers, which are running Windows. (tested on Windows 7)
It was written in [python](https://www.python.org/) and uses [PsTools](https://technet.microsoft.com/de-de/sysinternals/pstools.aspx) to send tasks between computers. 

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

