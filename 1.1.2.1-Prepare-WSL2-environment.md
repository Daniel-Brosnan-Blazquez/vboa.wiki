
# Introduction
This procedure covers the action to prepare the WSL2 environment for developing BOA.


# Pre-conditions

1. Windows 10 May 2020 (2004) update or later.
1. Docker Desktop for Windows


# Tested configurations

1. WSL version 2 with Ubuntu as a distro.


# Procedure

1. Install WSL2 to your machine:


    1. Open CMD as administrator and execute the following command:


```powershell
wsl --install
```
Note: if the command shows this output:


```
Installing: Windows Subsystem for Linux
A specified logon session does not exist. It may already have been terminated.
```
Check that HyperV is enabled in the Windows features:

    Open Control Panel -> Programs-> Programs and Features -> Turn Windows Feature on or off -> HyperV

    And, try again the step a as user administrator


    1. Restart your machine


    1. Enable WSL:

    Open Control Panel -> Programs-> Programs and Features -> Turn Windows Feature on or off -> Check Windows Subsystem for Linux
    1. Open the Microsoft Store, search for Ubuntu and install it.
    1. Check for Windows updates and make sure WSL has the last available version
    1. Launch the ‘Ubuntu’ app from the  _Start Menu_  to get started.
    1. Continue with the Linux distro setup as necessary with a username and password (we recommend using ''boa'' as a username).


    1. Update Ubuntu:


```bash
sudo su -
apt update && apt upgrade
```




    
1. Add your Windows user to the docker-users group:
    1. Open PowerShell as administrator and execute the following command:


```powershell
net localgroup docker-users "your-user-id" /ADD
```
Note: your-user-id is your local Windows user name, the one at the folder name under C:\Users\ .



    



*****

[[category.storage-team]] 
[[category.confluence]] 
