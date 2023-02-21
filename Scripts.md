## Scripts

There are two shell scripts included in the Github resources which need to be added to Jamf Pro before deployment:

* **DARE Update - Post Install Configuration**<br>
This script creates the launch daemons required for running the recurring cached and forced update checks. Without these daemons, the DARE Update agent will not run on a schedule. This script also allows you to write your DARE Update Access and Secret Keys locally incase the license configuration profile fails to install.<br><br>
_Note: If you are not using an MDM that supports deploying shell scripts, you can use the .PKG version included in the repository resources under the **Scripts > Launch Daemon Installer (For non-Jamf Pro customers)** directory._

* **DARE Update - Install or Update**<br>
This script is to be added to a Jamf Pro policy. The purpose of the script is to mark Apps for installs or forced updates. The script is also used to create the on-demand **Application Updates** policy in Self Service.

## Adding the Scripts to Jamf Pro

1. Within your downloaded Github resources, navigate to the **Scripts** directory and open the **DARE Update - Post Install Configuration.sh** file with your preferred text editor, then copy the entire content of the file to your clipboard<br><br><img width="874" alt="image" src="https://user-images.githubusercontent.com/67438911/220463343-44da7f4c-d50d-48b1-8dcd-9793474afece.png">

2. In Jamf Pro, navigate to **Settings > Computer management > Scripts** then click **New**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211845230-3f7dbf64-673c-47b1-9de8-1fc8a648e0a3.png)<br>
![image](https://user-images.githubusercontent.com/67438911/211845791-674fd86a-28ae-49ba-b4a2-8c78e6933f62.png)

3. In the **General** tab, set the Display Name as **DARE Update - Create Launch Daemons**, then set the Category as **DARE Update**<br><br><img width="386" alt="ss1" src="https://user-images.githubusercontent.com/67438911/220463932-bb9a5943-a0e4-4ae6-8b81-12118bd05af0.png">

4. Click the **Script** tab, then paste the contents of the file you copied to your clipboard in step 1 into the text editor area<br><br><img width="1242" alt="ss2" src="https://user-images.githubusercontent.com/67438911/220464353-cf1a394a-1aff-4ae2-a528-d543a2c3b25d.png">

5. Click the **Options** tab, and under **Parameter Labels** paste the following values and click **Save**:<br><br>`Parameter 4 - Specify your DARE Update Access Key here to ensure that if the license configuration profile fails to install, you can still access the cloud bucket (Optional, recommended)`<br><br>`Parameter 5 - Specify your DARE Update Secret Key here to ensure that if the license configuration profile fails to install, you can still access the cloud bucket (Optional, recommended)`<br><br>`Parameter 6 - Custom recurring cached update check interval in minutes. The default if no custom value is defined is 15 minutes (Optional: Do not modify unless necessary)`<br><br>`Parameter 7- Custom recurring forced update check interval in minutes. The default if no custom value is defined is 60 minutes (Optional: Do not modify unless necessary)`<br><br><img width="1089" alt="ss3" src="https://user-images.githubusercontent.com/67438911/220465580-4c6157b2-64a6-4163-ad3a-d8d0c16f4c21.png">


6. Repeat steps 1-5 for the **DARE Update - Install or Update.sh** script, labelling the script Display name **DARE Update - Install or Update**, then set the following Parameter Labels:<br><br>`Parameter 4 - Application Name (Use the Installation Format from the DARE Update App Catalog - E.g. Google Chrome)`<br><br>`Parameter 5 - Action (Options are "install" to have DARE Update install the App silently, "install-showProgress" to install with a progress prompt, "update" to mark an App for a forced update, or "selfService" when creating the Self Service Application Updates policy.)`<br><br>`Parameter 6 - Grace Period in Minutes (Only applicable if specifying "update" as the action. This is the amount of time the user has to save and quit the App before it quits automatically. Leave blank for 15 minutes)`<br><br>`Parameter 7 - Deferrals Allowed (Only applicable if specifying "update" as the action. This is the amount of times a user can defer an update prompt before being forced to update. Leave blank for no deferrals and just a grace period timer)`<br><br>`Parameter 8 - Minimum Deferral Window (Only applicable if specifying "update" as the action. This is the minimum time in minutes DARE Update will prompt users to update again after they defer. Leave blank for the the default value of 60 minutes)`<br><br><img width="1223" alt="ss4" src="https://user-images.githubusercontent.com/67438911/220466514-536689ae-bc20-43bc-84f7-ba57eed82291.png">

***

**Next Step: [Upload the Installer](https://github.com/dare-tech/dareupdate-public/wiki/DARE-Update-Installer)**





