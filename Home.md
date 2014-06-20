# VIG (Virtual Instances Generator)

VIG is a database instances generator. Currently it supports only __mysql__, but support to others RDBMSs will be added in future.

## Download

Clone the git repository. 

~~~~~~~~~~~~~~~~~~~
$ git clone https://github.com/ontop/vig.git
~~~~~~~~~~~~~~~~~~~

## Set Up Unit Tests

Several unit tests require the access to test databases. In case you want to ignore the unit tests during the build phase, you can do so in the standard maven way:

~~~~~~~~~~~~~~~~~~
mvn -Dmaven.test.skip=true install
~~~~~~~~~~~~~~~~~~

Another possibility is to configure the test databases on a machine. The unit tests require two databases, a database called **pumperTest** (whose sql dump can be found in the __databases/__ folder) and the npd database (whose sql dump can be found in [FactPages](http://sws.ifi.uio.no/project/npd-v2/)).

### Unit Tests Configuration File
The 

## Build

## Launch
### Set Up Configuration File
### Command Options