# Linux Users
Use `chmod +x <filename>` to allow the execution of the scripts.

# Making the Database Accessible
For the OCD Service to launch correctly the corresponding database must be accessible. If you have not changed the database configuration, this means that the derby database server has to be started. Therefore execute first the script _start_derby_server.bat_ (for Windows) or _start_derby_server.sh_ (for Linux) in the _/ocd/bin_ directory. You can terminate that process by running _shutdown_derby_server.bat_ or _shutdown_derby_server.sh_ respectively, or of course also by any other commons means.

# Running the Service
Once the database is accessible, you can launch the service on a single node LAS2peer network with the scripts _start_network.bat_ or _start_network.sh_ which are located in the _/bin_ directory. The service should be running within a few seconds and be available under the basepath _`http://127.0.0.1:8080/ocd/`_.

