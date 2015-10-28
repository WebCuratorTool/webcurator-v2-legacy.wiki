### Index of Questions
* Why can't I login with a new user I've created?
* How do I change where my harvests are being stored?
* Why isn't WCT using Heritrix 3.x?
* Can I set my own access codes for archiving to Rosetta?
* Why can't I find my harvests in Wayback?

***
**Q: Why can't I login with a new user I've created?**

A: Check that you have assigned a Role with the Login permission to your new User. By default a new User is not assigned to any Roles. Start by creating a new Role that at least has the Login permission checked. Then when viewing your list of Users, select the Roles icon under Action buttons.

***
**Q: How do I change where my harvests are being stored?**

A: Your harvest collection is stored by the WCT-Store module. The location of this store can by set via the wct-das.properties file, located in /<path to tomcat>/webapps/wct-store/WEB-INF/classes/. Each harvest is stored in a folder with the Target Instance number. Please note warc/arc files are only transferred here after the harvest has been completed.
```
# the base directory for the arc store
arcDigitalAssetStoreService.baseDir=C:/wct/store
```

***
**Q: Why isn't WCT using Heritrix 3.x?**

A: Unfortunately the time hasn't been taken to keep WCT up to date with the later versions of Heritrix. While the later versions do offer many benefits and enhancements/fixes, the architecture and implementation of Heritrix has changed significantly since v3. To allow WCT to use Heritrix v3.x will require major architectural changes to large components of WCT's codebase.
