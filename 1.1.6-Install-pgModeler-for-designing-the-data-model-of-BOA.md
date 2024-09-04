
# Introduction
This procedure covers the action to install the tool [pgModeler](https://pgmodeler.io/).

This tool is used to design the data model of [[BOA|BOA]].


# Estimated duration
4 hours.


# Pre-conditions

1. An available BOA development environment is ready to use.


# Procedure

1. Open a terminal and access as root

    


```bash
su -
```


    or

    


```bash
sudo su -
```



1. Install [Qt](https://www.qt.io/) from the available packages:


```bash
apt-get install qt5-default
apt-get install libqt5svg5-dev
```



1. Make sure [Qt](https://www.qt.io/) has been installed:


```bash
qmake -version
```



1. Install pkg-config from the available packages:


```bash
apt-get install pkg-config
```



1. Install libxml2-dev from the available packages:


```bash
apt-get install libxml2-dev
```



1. Make sure pkg-config and libxml2-dev are installed:


```bash
pkg-config libxml-2.0 --cflags --libs
```



1. Install libpq-dev from the available packages:


```bash
apt-get install libpq-dev
```



1. Download the [pgModeler](https://pgmodeler.io/) software from the page by clicking on "Download", then on "Source" and then selecting the latest stable release (no alpha, no beta) and clicking on "Get source":

    ![](images/storage/image2020-11-4_11-13-28.png)

    ![](images/storage/image2020-11-4_11-13-59.png)

    ![](images/storage/image2020-11-4_11-12-22.png)
1. Extract the package and go to the extracted folder:

     **IMPORTANT NOTE:**  replace PATH_TO_PGMODELER_PACKAGE and NAME_OF_PGMODELER_PACKAGE with the relevant values

    


```bash
cd PATH_TO_PGMODELER_PACKAGE
tar xzvf NAME_OF_PGMODELER_PACKAGE
```



1. Build the software downloaded from the [pgModeler](https://pgmodeler.io/) page:

     **IMPORTANT NOTE:**  replace PATH_TO_EXTRACTED_PGMODELER_PACKAGE with the relevant value


```bash
cd PATH_TO_EXTRACTED_PGMODELER_PACKAGE
export INSTALLATION_ROOT=/opt/pgmodeler
qmake -r CONFIG+=release PREFIX=$INSTALLATION_ROOT BINDIR=$INSTALLATION_ROOT PRIVATEBINDIR=$INSTALLATION_ROOT PRIVATELIBDIR=$INSTALLATION_ROOT/lib pgmodeler.pro
make
make install
```



1. Copy the starter file and give it execution permissions:


```bash
cp start-pgmodeler.sh pgmodeler.vars /opt/pgmodeler
chmod +x /opt/pgmodeler/start-pgmodeler.sh
```



1. Give read and execution permissions to /opt:


```bash
chmod +rx /opt
```



1. Now, you should be able to open the tool as normal user:

     **IMPORTANT NOTE:**  replace NORMAL_USER with the relevant value

    


```bash
sudo NORMAL_USER -
/opt/pgmodeler/start-pgmodeler.sh
```



1. Configure to hide "table extended attributes" pgModeler:

    Note: It is recommended to hide the "extended attributes" for a better view of the model. For doing this:

    Edit -> Settings -> General -> Hide table extended attributes
1. Configure to show only primary key as foreign key when adding relationships pgModeler:

    Note: default mode will add foreign key (primary key) + "_" + table name of the foreign key

    Edit -> Settings -> Relationships -> FK Settings & Patterns -> One-to-one | One-to-many | Many-to-Many -> Column (Source) as {sc}

    ![](images/storage/image2020-12-3_13-18-53.png)

    ![](images/storage/image2020-12-3_13-19-13.png)

    ![](images/storage/image2020-12-3_13-18-28.png)

    
1. Load the specific datamodel (for example, eboa_data_model.dbm). For doing this (loading eboa_data_model.dbm):

    File -> Load -> PATH_TO_EBOA/datamodel/eboa_data_model.dbm



*****

[[category.storage-team]] 
[[category.confluence]] 
