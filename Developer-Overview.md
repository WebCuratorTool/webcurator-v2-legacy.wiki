The Web Curator Tool (WCT) is written in Java and designed to run in Apache Tomcat. It has a flexible architecture, allowing the components of the tool to be distributed over multiple servers. The Documentation page provides more detail, including a system architecture document, and system administrator guides.

A WCT installation is made up of several components:

### The Control Centre (WCTCore)
* The Control Centre includes an access-controlled web interface where users control the tool.
* It has a database of selected websites, with associated permission records and other settings, and maintains a harvest queue of scheduled harvests.

### Harvest Agents (WCTHarvestAgent)
* When the Control Centre determines that a harvest is ready to start, it delegates it to one of its associated harvest agents.
* The harvest agent is responsible for crawling the website using the Heritrix web harvester, and downloading the required web content in accordance with the harvester settings and any bandwidth restrictions.
* Each installation can have more than one harvest agent, depending on the level of harvesting the organization undertakes.

### Digital Asset Store (WCTDigitalAssetStore)
* When a harvest agent completes a harvest, the results are stored on the digital asset store.
* The Control Centre provides a set of quality review tools that allow users to assess the harvest results stored in the digital asset store.
* Successful harvests can then be submitted to a digital archive for long-term preservation.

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