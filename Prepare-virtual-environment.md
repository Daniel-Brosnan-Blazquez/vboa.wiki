
# Introduction
This procedure covers the action to prepare the virtual environment for developing BOA.


# Pre-conditions

1. [VirtualBox ](https://www.virtualbox.org/)is installed


# Tested configurations

1. Ubuntu 20.04 (64 bits)


# Procedure

1. Create new virtual machine for hosting Ubuntu (64 bits):

    
    1. Set the following parameters:

    - Name: BOA

    - Type: Linux

    - Version: Ubuntu (64-bit)

    ![](images/storage/image2020-8-24_11-9-17.png)
    1. Set the Memory size as 4GB:

    ![](images/storage/image2020-8-24_11-12-20.png)
    1. Create a hard disk of 40GB:

    ![](images/storage/image2020-8-24_11-13-13.png)

    ![](images/storage/image2020-8-24_11-14-33.png)

    ![](images/storage/image2020-8-24_11-15-8.png)

    ![](images/storage/image2020-8-24_11-16-38.png)
    1. Final configuration should look like this:

    ![](images/storage/image2020-8-24_11-19-33.png)

    
1. Install operating system:
    1. Download the preferred operating system ([default Ubuntu 20.04](https://ubuntu.com/download/desktop/thank-you?version=20.04.1&architecture=amd64)):
    1. Double click on the virtual machine just created:

    ![](images/storage/image2020-8-24_11-22-35.png)
    1. Find the ISO image of the operating system:

    ![](images/storage/image2020-8-24_12-43-21.png)

    ![](images/storage/image2020-8-24_12-44-19.png)
    1. Follow specific instructions related to the selected operating system to install it (create a specific user, for example, boa).
    1. Once the operating system is installed, power off the guest operating system and increase the number of associated CPUs if possible (4 maximum):
    1. Select the virtual machine
    1. Click on settings

    ![](images/storage/image2020-8-24_13-43-51.png)
    1. Click on System → Processor and increase the number of CPUs:

    ![](images/storage/image2020-8-24_13-47-23.png)

    
    1. Set the RAM to 8 GB:

    
    1. Select the virtual machine
    1. Click on settings

    ![](images/storage/image2020-8-24_13-43-51.png)
    1. Click on System → Motherboard and set the Base Memory to 8192 MB:

    ![](images/storage/image2020-8-31_20-13-37.png)

    

    
1. Install Guest Additions CD image:
    1. Start virtual machine
    1. Execute the following commands (Instructions for Ubuntu 20.04):


```bash
sudo apt update
sudo apt upgrade
sudo apt install build-essential dkms linux-headers-$(uname -r)
```



    1. Click on Devices → Install Guest Additions CD image... 

    

    ![](images/storage/image2020-11-30_8-34-29.png)

    

    If you have your virtual machine window in a scale mode you are not going to see the options buttons above, therefore yo will have to return to the nominal display mode.

    To do this use the key combination:  **Host key ("right control" by default) + C** If your keyboard does not have this "right control" key, then you will have to choose another Host key:
    1. Inside your VirtualBox Manager go to:  **File → Preferences** 
    1. Then go to:  **Input → Virtual Machine →  Change your shortcut for Host Key Combination**   **→ OK** 

    ![](images/storage/image2020-11-25_9-33-52.png)

    

    

    
    1. Click on RUN (Instructions for Ubuntu 20.04):

    ![](images/storage/image2020-8-28_13-22-10.png)

    Check that the service is running with the following command:


```bash
ps faux|grep -i vbox
```


    Which should show a similar result to the following one:


```bash
root 1427 0.0 0.0 238184 2772 ? Sl 12:55 0:00 /usr/sbin/VBoxService --pidfile /var/run/vboxadd-service.sh
```




    
1. Configure VirtualBox Network to Bridged Adapter to be able to use the app on the host browser:

    ![](images/storage/image2022-04-06.PNG)

    

    If you have more than one network interface, choose the right one to connect the bridge in the "Name" dropdown menu.

    

    Now, instead of using localhost, use the IP of your guest to access the app through the host browser. To know the IP use the following command:

    


```bash
hostname -I | awk '{print $1}'
```



1. Configure as "Bidirectional" the Shared Clipboard and Drag'n'Drop options:

    ![](images/storage/image2020-8-28_13-40-17.png)
1. Restart the virtual machine and, now, the virtual environment for development should be ready to use.

Note for Ubuntu 20.04: if the window does not fit all the screen, modify the display settings (tested 1680 x 1050):

![](images/storage/image2020-8-28_13-3-58.png)



*****

[[category.storage-team]] 
[[category.confluence]] 
