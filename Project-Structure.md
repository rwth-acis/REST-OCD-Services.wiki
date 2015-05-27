#Introduction
This page gives you an overview over the file structure of the OCD Service Project. The focus will be ser on the _ocd_ directory where most service specific files are located (aside from the source code). Some other files will be discussed as well. For more information on the remaining files you may refer to the LAS2peer Template Project or LAS2peer documentation.

# Source Code
The actual source code of the service is located under _src/main_. The most important class is probably the _src/main/i5/las2peer/services/ocd/ServiceClass.java_ which contains the entire Service API. You will also find the META-INF directory with the persistence.xml that is used for testing purposes. For more information on this aspect take a look at [Database Configuration](Database Configuration).

The source code for the jUnit tests is in _src/test_. This directory includes also the _src/test/i5/las2peer/services/ocd/DatabaseInitializer.java_ which can be used for database initialisation. For more information please refer to [Build Process](Build Process).

# OCD Directory
The _ocd_ directory contains most files apart from the source code which are specific to the OCD Service. You will find the following subdirectories.

+ _bin_: Comprises scripts for launching and shutting down the Derby database server and to launch the ij tool for Derby database monitoring.
+ _derby_: Contains the Derby properties file configuring the Derby database. Once the database is created, e.g. through certain build targets or by running the OCD service, this will also include the database itself in the _derby/db_ folder as well as the database log.
+ _doca_: Provides an implementation of the socalled Detecting Overlapping Communities Algorithm (DOCA). It is compiled for Windows only and therefore not enabled in the current service configuration.
+ _eclipselink_: Contains the actual persistence.xml used for running the service (i.e. for anything other than jUnit testing). Any log files for database creation or dropping created by the EclipseLink JPA persitence provider will also be stored here.
+ _ivy_: Contains an _ocd_ivy.xml_ file to load the service's dependencies via Ivy. Note that there is an additional _ivy.xml_ and _ivy.settings_ file for dependencies required by LAS2peer under _etc/ivy_ from the root directory.
+ _lfr_: Provides an application from Lancichinetti for calculating the LFR benchmarks he introduced (for directed and weighted graphs). It is compiled once for each Linux and Windows.
+ _test_: Contains a folder with data files for jUnit test input. An additional folder for test output files may be created during the build.
+ _yGuard_: Any log files of the obfuscation process will be stored here. Please refer to [Deploying the OCD Service](Deploying the OCD Service) for more information.

# Other Important Resources
+ _export_: This directory contains a copy of the service jar, the obfuscated service jar and jUnit test reports. Please refer to [Build Process](Build Process) for more information.
+ _service_: This directory contains the service jar. Please refer to [Build Process](Build Process) for more information.
+ _ocd_build.xml_: The build file for the OCD Service. Please do only make use of this build file. Please refer to [Build Process](Build Process) for more information.
+ _derby.conf_: Upstart script for the Derby database. Please refer to [Deploying the OCD Service](Deploying the OCD Service) for more information.
+ _ocd.conf_: Upstart script for the OCD Service. Please refer to [Deploying the OCD Service](Deploying the OCD Service) for more information.
+ _bin/start_network.bat_ and _bin/start_network.sh_: Skripts for launching the OCD Service. Please refer to [Running the OCD Service](Running the OCD Service) for more information.
+ _etc/ant_configuration/user.properties_: Ant property file for user agent generation. Please refer to [User Management and Authentication](User Management and Authentication) for more information.
+ _etc/startup/passphrases.txt_: Password storage for preinstalled users. Please refer to [User Management and Authentication](User Management and Authentication) for more information.