## Scripts

There are two shell scripts included in the Github resources which need to be added to Jamf Pro before deployment:

* **DARE Update - Create Launch Daemons**<br>
This script creates the launch daemons required for running the recurring cached and forced update checks. Without these daemons, the DARE Update agent will not run on a schedule.<br><br>
_Note: If you are not using an MDM that supports deploying shell scripts, you can use the .PKG version included in the repository resources under the **Scripts > Launch Daemon Installer (For non-Jamf Pro customers)** directory._

* **DARE Update - Install or Update**<br>
This script is to be added to a Jamf Pro policy. The purpose of the script is to mark Apps for installs or forced updates. The script is also used to create the on-demand **Application Updates** policy in Self Service.

## Adding the Scripts to Jamf Pro


