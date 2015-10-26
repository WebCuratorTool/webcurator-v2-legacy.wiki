The Web Curator Tool is able to archive harvests to the Rosetta Digital Preservation System (DPS). The National Library of New Zealand currently uses Rosetta DPS for archiving their harvests from WCT.

All configuration for this integration is inside wct-das.properties. Located in **/<_path to tomcat_>/webapps/wct-store/WEB-INF/classes/**
* First enable Rosetta DPS archiving
```
# The archive type to use for this installation (one of: fileArchive, omsArchive, dpsArchive).
arcDigitalAssetStoreService.archive=dpsArchive
```


#OMS Codes (Rosetta)
dpsArchive.dnx_open_access=1020
dpsArchive.dnx_published_restricted=1021
dpsArchive.dnx_unpublished_restricted_location=1022
dpsArchive.dnx_unpublished_restricted_person=1023

dpsArchive.pdsUrl=http://slbpdsdev.natlib.govt.nz/pds
dpsArchive.ftpHost=hokai.natlib.govt.nz
dpsArchive.ftpUserName=indigoftp
dpsArchive.ftpPassword=ind3g0
dpsArchive.dpsUserInstitution=INS00
dpsArchive.dpsUserName=NLNZwct
dpsArchive.dpsUserPassword=Password01
dpsArchive.materialFlowId=52063
dpsArchive.producerId=51920
dpsArchive.depositServerBaseUrl=http://slbdpsdev.natlib.govt.nz
dpsArchive.producerWsdlRelativePath=/dpsws/deposit/ProducerWebServices?wsdl
dpsArchive.depositWsdlRelativePath=/dpsws/deposit/DepositWebServices?wsdl






