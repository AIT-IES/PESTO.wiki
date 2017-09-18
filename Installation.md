## General Information
PESTO is a tool to execute tasks parallel on different computers, which are running Windows. (tested on Windows 7)
It was written in [python](https://www.python.org/) and uses [PsTools](https://technet.microsoft.com/de-de/sysinternals/pstools.aspx) to send tasks between computers. 

## Installing Python
To run PESTO, python 3 needs to be installed on all of your computers.

U can download the latest version of python form [here](https://www.python.org/downloads/windows/).

After downloading it, run the installer and choose: Add Python 3.X to PATH

da kommt ein Bild

choose: Customize Installation and install for all users:

noch ein Bild 

und noch ein

## Activating the Administrator account
PsExec executes commands remotely as THE Administrator. On the Master u need the Administrator account because PsExec needs to be ran as Administrator. (there are differences between a user with administrator rights and the Administrator, if u run a command line as administrator and call psexec for remote execution it wont work, but if u run a simple command line (as any user) and call psexec with the 'runas /user:administrator' it will work because the runas command calls the Administrator account)  

On the Clients u need the Administrator account to let psexec execute commands as administrator and to have the proper rights.

### Check Administrator account

If the Administrator account is activated, u can check it from the Control Panel( -> User Accounts and Family Safety -> User Accounts -> manage another account) or by typing the line to the command line:
     
    net user Administrator

2 Bilder (control Panel und command line)

### Activate Administrator account

To activate the Administrator account type in the command line (ran as Administrator):

    net user Administrator /active:yes

