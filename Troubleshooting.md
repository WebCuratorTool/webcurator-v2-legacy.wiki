### General Help
* Refer to the current [User Manual](https://github.com/DIA-NZ/webcurator/wiki/Documentation) and [System Administrator Guide](https://github.com/DIA-NZ/webcurator/wiki/Documentation).

### Problems Harvesting
If you are having issues with the following:
* incomplete harvests
* harvests aborting
* the quality of completed harvests (missing images/pages/resources)

Here are some things to check
* Make sure you have at least one WCT Harvest Agent running

### System Administrators
If you experiencing any issues where WCT doesn't appear to be functioning correctly, a good place to start is checking the application logs. These should be located within the "logs" folder of your Tomcat instance.
The three application logs that the WCT components produce are:
* wct-core.log
* wct-das.log
* wct-agent.log

Identify any warnings or errors that relate to actions you are performing within WCT, ie. if you are having problems harvesting a Target, look for the Target ID number within the logs (a Target ID can be found within the WCT UI).