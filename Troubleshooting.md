## General Help
* Refer to the current [User Manual](https://github.com/DIA-NZ/webcurator/wiki/Documentation) and [System Administrator Guide](https://github.com/DIA-NZ/webcurator/wiki/Documentation).

## Problems Harvesting
If you are having issues with the following:
* incomplete harvests
* harvests aborting
* the quality of completed harvests (missing images/pages/resources)

Here are some things to check
#### Harvest Agents Running
Make sure you have at least one WCT Harvest Agent running. A Harvest Agent is the component of WCT that actually performs the crawl of your Target website. From the WCT Home screen, go to **general** under **Harvester Configuration** and you should see a list of your available Harvest Agents.

#### Bandwidth Exceeded
Daily bandwidth caps can be set for your Harvest Agents. If you cap is exceeded then WCT will prevent any further harvests from completing for that day. From the WCT Home screen, go to **bandwidth** under **Harvester Configuration** and you can set the bandwidth limits and thresholds for each day.

#### Harvest Logs
Once a Target Instance starts to harvest, a number of log files get generated. Upon opening a running Target Instance, go to the **logs** tab. Two logs that are useful for troubleshooting are crawl.log and local-errors.log. Definitions for the status codes in crawl.log can be found in the [Heritrix documentation](http://crawler.archive.org/articles/user_manual/glossary.html).

#### Harvester Profiles
Harvester profiles contain the settings that control how a harvest behaves. These are based on Heritrix profiles and set how a website is crawled buy the Harvest Agent. Consult the [Heritrix manual](http://crawler.archive.org/articles/user_manual/config.html) on how to configure your profiles.

## System Administrators
If you experiencing any issues where WCT doesn't appear to be functioning correctly, a good place to start is checking the application logs. These should be located within the "logs" folder of your Tomcat instance.
The three application logs that the WCT components produce are:
* wct-core.log
* wct-das.log
* wct-agent.log

Identify any warnings or errors that relate to actions you are performing within WCT, ie. if you are having problems harvesting a Target, look for the Target ID number within the logs (a Target ID can be found within the WCT UI).