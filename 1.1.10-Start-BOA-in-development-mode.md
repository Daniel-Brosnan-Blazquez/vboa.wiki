
# Introduction
This procedure covers the action to start BOA in development mode.


# Pre-conditions

1. An available BOA development environment is ready to use.


# Procedure

1. Start the BOA virtual environment
1. Start containers:


```bash
sudo su -
docker start boa_app_dev boa_database_dev
```



1. Now, the BOA portal should be available through the following address: https://localhost:80 (if using WSL, change localhost for WSL service IP)![](images/storage/image2020-9-2_15-44-29.png)
1. Access through the console should be available with the following command (using the specific host user created, for example, s2boa):

    


```bash
docker exec -it -e HOME=/home/s2boa -u s2boa boa_app_dev /bin/bash
```






*****

[[category.storage-team]] 
[[category.confluence]] 
