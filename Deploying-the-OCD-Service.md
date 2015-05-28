# Swagger Endpoint
Before you execute the build the endpoint URL in the method `getSwaggerApiDeclaration(...)` for the generation of the Swagger documentation must be adapted to suit the URL through which the service will be accessed. This should include the host, the port and possibly other parts of the URL.

# Building
If you want to deploy the OCD Service to a server, the service must first be build. There are two basic alternatives. Either you directly build the project on the machine where it should be deployed, or you build it on some other machine and then move the files to their designated location. You will have to execute the _jar_ target in order to create the service jar. Please refer to [Build Process](Build Process) for more information. Make sure you also generate the user agents for any required user accounts through the target _generate_configs_.

# Public Deployment: Obfuscation
The OCD Service makes heavy use of the archive _y.jar_ which is part of the commercial yFiles framework by yWorks. The Chair i5 of RWTH Aachen University has a license allowing the usage of this software. However, it is not allowed to make this library publicly accessible to others. Therefore, if you intend to deploy the OCD Service on a public machine (accessible to people which are not affiliated with the chair) you must obfuscate that library. For this purpose you will require the archive _yguard.jar_ which is offered for free by yWorks. The _obfuscate_ target will help you with the obfuscation. Please refer to [Build Process](Build Process) for more information. For the obfuscation requirements concerning yFiles and more information on yGuard please refer to the corresponding documentation by yWorks. Also make sure that the yGuard log file under _ocd/yGuard/log.xml_ is not being deployed.

# Linux Autostart
When deploying on Linux servers you can use the Upstart scripts derby.conf and ocd.conf to ensure that the service will automatically be restarted. Note that they must still be adapted to fit the location of the service's root directoy. Once this is done you can enable the autostart by moving both scripts to the folder _etc/init_ under the system's root directory.

# Additional Aspects
There are a few additional aspects that should be taken under consideration. First of all, there are several project folders which do not need to be deployed. After completing the build, only the following resources are relevant for the service execution, any others may be removed.

+ _etc_ directory (without _ant_configuration_ and _ivy_)
+ _lib_ directory
+ _log_ directory
+ _ocd_ directory (without _ivy_, _test_ and _yGuard_)
+ _service_ directory (in the case of a public deployment, the standard service jar must be replaced by the obfuscated one)
+ derby.conf
+ ocd.conf
+ LICENSE
+ NOTICE
+ README.md

Please keep in mind again that in the case of a public deployment the yGuard log file must not be deployed.

Also, when deploying on a Linux system, make sure with `chmod +x <filename>` that the execution of all relevant scripts and programs is allowed. Besides the scripts to launch the service and the database this includes also the LFR Benchmark Application. Please refer to [Project Structure](Project Structure) for more information.

Remember also that the Security Policy Files of the JRE being used on the server will most likely have to be changed, just like for any other LAS2peer service. Please refer to the LAS2peer Template Project for more information.