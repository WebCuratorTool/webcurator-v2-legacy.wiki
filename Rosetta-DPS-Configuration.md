The Web Curator Tool is able to archive harvests to the Rosetta Digital Preservation System (DPS). The National Library of New Zealand currently uses Rosetta DPS for archiving their harvests from WCT.

All configuration for this integration is inside wct-das.properties. Located in **/<_path to tomcat_>/webapps/wct-store/WEB-INF/classes/**
* First enable Rosetta DPS archiving
```
# The archive type to use for this installation (one of: fileArchive, omsArchive, dpsArchive).
arcDigitalAssetStoreService.archive=dpsArchive
```

* Configure the Rosetta Server details
```
dpsArchive.pdsUrl=http://xxxserverxxx.xxx.xxx.xx/pds
dpsArchive.ftpHost=xxxftpserverxxx.xxx.xxx.xx
dpsArchive.ftpUserName=<ftp_username>
dpsArchive.ftpPassword=<ftp_password>
dpsArchive.dpsUserInstitution=INS00
dpsArchive.dpsUserName=<rosetta_username>
dpsArchive.dpsUserPassword=<rosetta_password>
dpsArchive.materialFlowId=<rosetta_material_flow_ID>
dpsArchive.producerId=<rosetta_producer_ID>
dpsArchive.depositServerBaseUrl=http://xxxserverxxx.xxx.xxx.xx
dpsArchive.producerWsdlRelativePath=/dpsws/deposit/ProducerWebServices?wsdl
dpsArchive.depositWsdlRelativePath=/dpsws/deposit/DepositWebServices?wsdl
```

* Set your access restriction codes
```
#OMS Codes (Rosetta)
dpsArchive.dnx_open_access=1020
dpsArchive.dnx_published_restricted=1021
dpsArchive.dnx_unpublished_restricted_location=1022
dpsArchive.dnx_unpublished_restricted_person=1023
```


***

DPSArchive uses the following two parameters to determine whether a custom deposit form needs to be displayed before submitting an HTML Serial harvest. Configure the following parameters to reflect:
* the name of the agency that would normally harvest/ingest HTML serials, and
* the Dublin Core "Type" that would represent the target for an HTML serial.

(If there are more than one value for each of these, separate them using comma.)
```
dpsArchive.htmlSerials.agencyNames=Electronic Serials Harvesting
dpsArchive.htmlSerials.targetDCTypes=eSerial,eMonograph
```

URLs that WCT Core would use to display the custom deposit form for each of the target types, separated by comma. A note on the format of this URL:
* If WCT Core and WCT Digital Asset Store are deployed in the same Tomcat instance, use a relative URL.
* If they are deployed in different machines or Tomcat instances, use absolute URL based on WCT DAS' host/port.
```
dpsArchive.htmlSerials.customDepositFormURLs=/wct-store/customDepositForms/rosetta_custom_deposit_form.jsp,/wct-store/customDepositForms/rosetta_custom_deposit_form.jsp
```

* The material flow ID for each of the target types, separated by comma. There should be one entry for each target type defined above.
```
dpsArchive.htmlSerials.materialFlowIds=52063,52063
```

* The IE Entity Type for each of the target types, separated by comma. There should be one entry for each target type defined above.
```
dpsArchive.htmlSerials.ieEntityTypes=HTMLSerialIE,HTMLSerialIE
```








