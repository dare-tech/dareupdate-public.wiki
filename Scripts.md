## Scripts

There are three shell scripts included in the Github resources which need to be added to your MDM:

* **DARE Update - Deployment and Config**<br>
This script deploys the latest version of DARE Update and allows you to write your DARE Update Access and Secret Keys locally incase the license configuration profile fails to install.
Additionally, you can change the DARE Update run daemon frequency from the default value of 15 minutes if required.
<br><br>_Note: If you are not using an MDM that supports deploying shell scripts, you can use the .PKG version included in the repository resources under the **Scripts > Latest Version PKG Installer (For non-Jamf Pro customers)** directory._

* **DARE Update - Install or Update**<br>
This script is to be added to a Jamf Pro policy. The purpose of the script is to mark Apps for installs or urgent forced updates. The script is also used to create the on-demand **Application Updates** policy in Self Service.

* **DARE Update - Collect Local Logs**<br>
If you are a Jamf Pro customer, you can utilise this script to collect the DARE Update logs and upload them to inventory records of computers that have errors.

## Adding the Scripts to Jamf Pro

1. Within your downloaded Github resources, navigate to the **Scripts** directory and open the **DARE Update - Post Install Configuration.sh** file with your preferred text editor, then copy the entire content of the file to your clipboard<br><br>![image](https://github.com/admccarty/DARE-Update/assets/40456742/5ec32f8d-218d-4837-b710-8426af5c5900)



2. In Jamf Pro, navigate to **Settings > Computer management > Scripts** then click **New**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211845230-3f7dbf64-673c-47b1-9de8-1fc8a648e0a3.png)<br>
![image](https://user-images.githubusercontent.com/67438911/211845791-674fd86a-28ae-49ba-b4a2-8c78e6933f62.png)

3. In the **General** tab, set the Display Name as **DARE Update - Create Launch Daemons**, then set the Category as **DARE Update**<br><br><img width="366" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/e831e88a-ddbc-4491-aab1-70272ec6fe2b">


4. Click the **Script** tab, then paste the contents of the file you copied to your clipboard in step 1 into the text editor area<br><br><img width="1235" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/d9fc7505-cbcd-4ef9-8da1-9598ec366ae6">


5. Click the **Options** tab, and under **Parameter Labels** paste the following values and click **Save**:<br><br>`Parameter 4 - Specify your DARE Update Access Key here to ensure that if the license configuration profile fails to install, you can still access the cloud bucket (Optional, recommended)`<br><br>`Parameter 5 - Specify your DARE Update Secret Key here to ensure that if the license configuration profile fails to install, you can still access the cloud bucket (Optional, recommended)`<br><br>`Parameter 6 - Custom recurring DARE Update run interval. The default value when no custom value is defined is 15 minutes (Optional: Do not modify unless necessary)`<br><br>`Parameter 7 - Leave this value blank to download and install the latest version of DARE Update, or specify 0 if you wish to install a specific DARE Update version separately`<br><br>`Parameter 8 - Leave this value blank to verify the signing information for the DARE Update installer, or specify 0 if you wish to disable signing verification for the installer (not recommended)`<br><br><img width="1234" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/458dd6c7-4cea-4284-8dfc-70b1eae16ab0">



6. Repeat steps 1-5 for the **DARE Update - Install or Update.sh** script, labelling the script Display name **DARE Update - Install or Update**, then set the following Parameter Labels:<br><br>`Parameter 4 - Application Name (Use the Installation Format from the DARE Update App Catalog - E.g. Google Chrome)`<br><br>`Parameter 5 - Action (Options are "install" to have DARE Update install the App silently, "install-showProgress" to install with a progress prompt, "update" to mark an App for a forced update, or "selfService" when creating the Self Service Application Updates policy.)`<br><br>`Parameter 6 - Grace Period in Minutes (Only applicable if specifying "update" as the action. This is the amount of time the user has to save and quit the App before it quits automatically. Leave blank for 15 minutes)`<br><br>`Parameter 7 - Deferrals Allowed (Only applicable if specifying "update" as the action. This is the amount of times a user can defer an update prompt before being forced to update. Leave blank for no deferrals and just a grace period timer)`<br><br>`Parameter 8 - Minimum Deferral Window (Only applicable if specifying "update" as the action. This is the minimum time in minutes DARE Update will prompt users to update again after they defer. Leave blank for the the default value of 60 minutes)`<br><br><img width="1223" alt="ss4" src="https://user-images.githubusercontent.com/67438911/220466514-536689ae-bc20-43bc-84f7-ba57eed82291.png">


7. If you are a Jamf Pro customer, repeat steps 1-5 for the **DARE Update - Collect Local Logs.sh** script, labelling the script Display name **DARE Update - Collect Local Logs**, then set the following Parameter Labels:<br><br>`Parameter 4 - Jamf Pro URL`<br><br>`Parameter 5 - API Username`<br><br>`Parameter 6 - API Password`<br><br><img width="858" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/b42ad40e-d916-4812-af1d-608322fe9932">


***

**Next step: [Create Smart Computer Groups](https://github.com/dare-tech/dareupdate-public/wiki/Installation-Status-Smart-Group)**





