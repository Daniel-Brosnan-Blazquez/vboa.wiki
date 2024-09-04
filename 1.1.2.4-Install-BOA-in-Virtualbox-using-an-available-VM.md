
# Introduction
This procedure covers the action to install BOA in development mode using an available VM.


# Available VMs

# Procedure

1. Import one of the available VMs (File → Import Appliance):

    ![](images/storage/image2020-9-2_17-59-35.png)

    ![](images/storage/image2020-9-2_18-1-5.png)

    ![](images/storage/image2020-9-2_18-1-37.png)
1. Update repositories (plus the repository of the tailored BOA if available):


```bash
cd ~/workspace/eboa
git pull
cd ~/workspace/vboa
git pull
```
(plus the repository of the tailored BOA if available, for example, s2boa):


```bash
cd ~/workspace/s2boa
git pull
```



1. Start containers:


```bash
sudo su -
docker start boa_app_dev boa_database_dev
```



1. Now, the BOA portal should be available through the following address: [https://localhost:](https://localhost)

    Default credentials to access: [[Default credentials|Default-credentials]]![](images/storage/image2020-9-2_15-44-29.png)
1. Access through the console should be available with the following command (using the specific host user created, for example, s2boa):

    


```bash
docker exec -it -e HOME=/home/s2boa -u s2boa boa_app_dev /bin/bash
```






*****

[[category.storage-team]] 
[[category.confluence]] 
