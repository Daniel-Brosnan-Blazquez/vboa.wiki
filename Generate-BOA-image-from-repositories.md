
# Introduction
This procedure covers the action to generate the BOA image for deployment directly from the local version of the repositories.

Note: References to s2boa included for completeness regarding the installation of a tailored BOA.


# Pre-conditions

1. Procedure:

    [Install BOA in development mode from scratch](https://confluence.elecnor-deimos.com/display/BOA/Install+BOA+in+development+mode+from+scratch?src=contextnavpagetreemode)has been successfully executed.


# Procedure

1. Change user to root:


```bash
sudo su -
```



1. Export path to resources:

    Note: this path is where the repositories for eboa, vboa, the tailored BOA and ORC packages are located.


```bash
export PATH_TO_RESOURCES=PATH_TO_REPOSITORIES_AND_PACKAGES
```



1. Export the UID of the user which will be shared with BOA in the deployment platform:

Note: replace 1003 with the proper ID of the relevant user.


```bash
export BOA_UID=1003
```



1. Export version of BOA deployment (for example 0.1.54):


```bash
export VERSION=0.1.54
```



1. Generate the BOA image:

    Note: replace s2boa and s2vboa references by the relevant names of the tailored BOA


```bash
$PATH_TO_RESOURCES/s2boa/generate_docker_image.sh -e $PATH_TO_RESOURCES/eboa/ -v $PATH_TO_RESOURCES/vboa/ -d $PATH_TO_RESOURCES/vboa/Dockerfile -p $PATH_TO_RESOURCES/vboa/Dockerfile.pkg -o $PATH_TO_RESOURCES/orc_minarc -t $PATH_TO_RESOURCES/s2boa/ -a s2vboa -c $PATH_TO_RESOURCES/s2boa/src/boa_config/ -l $VERSION -u $BOA_UID
```


    Once it is finished, you will see an output like the following containing the path to the docker image:


```bash
BOA image exported in: /tmp/tmp.Pq9kQYgh3L/boa.tar
Removing temporal docker container and image
boa_app
boa_app
Untagged: boa:latest
Deleted: sha256:c8de418a20e34f60e84e50eaf827941550846879f8e8fc97bccc9a901b42c15e
Untagged: boa:0.1.54
Deleted: sha256:fe2865914a383dc1932136ae51c2972f0f49441e3409b74360bab28ff57e6398
```






*****

[[category.storage-team]] 
[[category.confluence]] 
