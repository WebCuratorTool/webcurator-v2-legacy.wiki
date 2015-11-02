## About
The Web Curator Tool (WCT) is written in Java and designed to run in Apache Tomcat. It has a flexible architecture, allowing the components of the tool to be distributed over multiple servers. The Documentation page provides more detail, including a system architecture document, and system administrator guides.

A WCT installation is made up of several components:

* the WCT Core (including the web server, scheduler and other central components)
* a relational database
* the WCT Digital Asset Store (where harvesteed material is held prior to archiving)
* one or more Harvest Agents (responsible for gathering web content)

The components communicate using SOAP over HTTP, so can be distributed across mulitple machines, (including machines using different operating systems). The WCT can be installed on any platform that supports Apache Tomcat, and has been tested on Red Hat Linux, Solaris, and (to a lesser extent) Microsoft Windows. Three relational databases are officially supported: Oracle, MySQL and PostgreSQL, though any of the databases supported by Hibernate ought to work.


### License

The Web Curator Tool is free software distributed under the terms of the Apache Public License (version 2), and itself makes use of part or all of several other open-source components. These include:

* Heritrix (version 1.14.1): web harvesting
* [Wayback](http://archive-access.sourceforge.net/projects/wayback/) (version 1.2): access to ARC files
* Acegi Security System (version 1.0.1)
* [Apache Axis](http://axis.apache.org/axis/) (version 1.3): SOAP data transfer
* [Apache Commons Logging](http://commons.apache.org/proper/commons-logging/) (version 1.0.4)
* Hibernate (version 3.0.X): database connectivity
* Quartz (version 1.5.2): scheduling
* Spring Application Framework (version 1.2.X)