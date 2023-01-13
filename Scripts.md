## Scripts

There are two shell scripts included in the Github resources which need to be added to Jamf Pro before deployment:

* **DARE Update - Create Launch Daemons**<br>
This script creates the launch daemons required for running the recurring cached and forced update checks. Without these daemons, the DARE Update agent will not run on a schedule.<br><br>
_Note: If you are not using an MDM that supports deploying shell scripts, you can use the .PKG version included in the repository resources under the **Scripts > Launch Daemon Installer (For non-Jamf Pro customers)** directory._

* **DARE Update - Install or Update**<br>
This script is to be added to a Jamf Pro policy. The purpose of the script is to mark Apps for installs or forced updates. The script is also used to create the on-demand **Application Updates** policy in Self Service.

## Adding the Scripts to Jamf Pro

1. Within your downloaded Github resources, navigate to the **Scripts** directory and open the **DARE Update - Create Launch Daemons.sh** file with your preferred text editor, then copy the entire content of the file to your clipboard<br><br>
![image](https://user-images.githubusercontent.com/67438911/211844270-629da8c2-389b-4847-bd19-dc1ec5798b3c.png)

2. In Jamf Pro, navigate to **Settings > Computer management > Scripts** then click **New**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211845230-3f7dbf64-673c-47b1-9de8-1fc8a648e0a3.png)<br>
![image](https://user-images.githubusercontent.com/67438911/211845791-674fd86a-28ae-49ba-b4a2-8c78e6933f62.png)

3. In the **General** tab, set the Display Name as **DARE Update - Create Launch Daemons**, then set the Category as **DARE Update**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211846743-47ebfb63-4cfd-4273-a11a-1191d4b9d251.png)

4. Click the **Script** tab, then paste the contents of the file you copied to your clipboard in step 1 into the text editor area<br><br>
![image](https://user-images.githubusercontent.com/67438911/211849215-8129baac-75fc-46d6-8a46-dccb0cdd789c.png)

5. Click the **Options** tab, and under **Parameter Labels** paste "**Recurring cached update check interval in minutes. The default if no custom value is defined is 180 minutes**" into Parameter 4, and "Recurring forced update check interval in minutes. The default if no custom value is defined is 60 minutes" into Parameter 5, then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211850676-ef8344d7-a3ca-4f4c-b3d3-ec69a8b1adaf.png)

6. Repeat steps 1-5 for the **DARE Update - Install or Update.sh** script, labelling the script Display name **DARE Update - Install or Update**, then set the following Parameter Labels:<br><br>`Parameter 4 - Application Name (Use the format from the DARE Update App catalog (www.dare.tech/applications) - E.g. Google Chrome)`<br><br>`Parameter 5 - Action (Options are "install" to have DARE Update install the App, "update" to have DARE Update attempt to force the App to update or "selfService" when creating the Self Service Application Updates policy.)`<br><br>`Parameter 6 - Grace Period in Minutes (Only required if specifying "update" as the action. This is the amount of time the user has to save and quit the App before it quits automatically. Leave blank for 15 minutes)`<br><br>`Parameter 7- Deferrals Allowed (Only required if specifying "update" as the action. This is the amount of times a user can defer an update prompt before being forced to update. Leave blank for no deferrals and just the grace period timer)`<br><br>
![image](https://user-images.githubusercontent.com/67438911/211857563-d2405ae6-6772-458e-9471-f81008071d6d.png)

***

**Next Step: [Upload the Installer](https://github.com/dare-tech/dareupdate-public/wiki/DARE-Update-Installer)**





