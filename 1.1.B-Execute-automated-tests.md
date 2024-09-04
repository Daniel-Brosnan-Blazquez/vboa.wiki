
# Introduction
This procedure covers the action to execute the automatic tests for BOA in the development environment.

Note: References to s2boa included for completeness regarding the installation of a tailored BOA.


# Pre-conditions

1. Procedure:

    [Install BOA in development mode from scratch](https://confluence.elecnor-deimos.com/display/BOA/Install+BOA+in+development+mode+from+scratch?src=contextnavpagetreemode)has been successfully executed.


# Procedure
Note: the tests are executed activating the coverage analysis of code.


1. Access through the console with the following command (using the specific host user created, for example, s2boa):


```bash
docker exec -it -e HOME=/home/s2boa -u s2boa boa_app_dev /bin/bash
```



1. Execute EBOA tests:


```bash
cd /eboa/src
py.test -vv tests/ eboa/ingestions --cov-report html:tests/tmp/code_coverage_analysis --cov-branch --cov=eboa
```



1. Execute VBOA tests:


```bash
cd /vboa/src/vboa
source scl_source enable rh-ruby27; py.test -vv tests
```






*****

[[category.storage-team]] 
[[category.confluence]] 
