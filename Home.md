[[images/wct-banner.jpg]]

The Web Curator Tool (WCT) is an open-source workflow management application for selective web archiving. It is designed for use in libraries and other collecting organisations, and supports collection by non-technical users while still allowing complete control of the web harvesting process. It is integrated with the Heritrix web crawler and supports key processes such as permissions, job scheduling, harvesting, quality review, and the collection of descriptive metadata.

WCT was developed in 2006 as a collaborative effort by the National Library of New Zealand and the British Library, initiated by the International Internet Preservation Consortium. WCT is available under the terms of the Apache Public License.


## Latest Release

### WCT 1.6.1 Released (9th May 2014)

Release 1.6.1 of the Web Curator Tool is now available on Sourceforge. This version includes bugfixes and enhancements developed by the National Library of New Zealand between July and November 2013. This release streamlines the Webcurator workflow by adding date pickers for date fields; a heat map when scheduling harvests; harvest optimisation; Target description search and non-English character support. These features will benefit all existing WCT users and we recommend that users upgrade to 1.6.1

* [Release Notes](/DIA-NZ/webcurator/wiki/documents/v1.6.1/WCT_release_notes_v1.6.1GA.txt)
* [User Manual](/DIA-NZ/webcurator/wiki/documents/v1.6.1/WCT_User_Manual_v1.6.1.pdf)
* [Download](https://github.com/DIA-NZ/webcurator/releases/tag/1.6.1)



## Developer Notes

The Web Curator Tool (WCT) is written in Java and designed to run in Apache Tomcat. It has a flexible architecture, allowing the components of the tool to be distributed over multiple servers. The Documentation page provides more detail, including a system architecture document, and system administrator guides.

A WCT installation is made up of several components:

* the WCT Core (including the web server, scheduler and other central components)
* a relational database
* the WCT Digital Asset Store (where harvesteed material is held prior to archiving)
* one or more Harvest Agents (responsible for gathering web content)

The components communicate using SOAP over HTTP, so can be distributed across mulitple machines, (including machines using different operating systems). The WCT can be installed on any platform that supports Apache Tomcat, and has been tested on Red Hat Linux, Solaris, and (to a lesser extent) Microsoft Windows. Three relational databases are officially supported: Oracle, MySQL and PostgreSQL, though any of the databases supported by Hibernate ought to work.
