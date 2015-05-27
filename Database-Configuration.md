# JPA and persistence.xml
The service makes use of the Java Persistence API (JPA) specification to simplify database access. The JPA implementation that is being used is EclipseLink. If you want to use the service with another database or change some aspects of the database configuration you must adapt the following files accordingly.
+ _/ocd/eclipselink/persistence.xml_: This database configuration is used for the actual execution of the service through the service jar (e.g. when running _/bin/start_network.bat_)
+ _/src/META-INF/persistence.xml_: This database configuration is used during jUnit testing.
