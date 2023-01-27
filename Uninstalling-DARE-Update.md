If you wish to uninstall DARE Update, you can do so using the included uninstaller executable either via command line or by utilising a Jamf Pro policy.

## Uninstall via Command Line

To uninstall DARE Update via the command line, run the below command in Terminal:

`sudo /Library/Application\ Support/DARE/Bin/uninstall`

## Uninstall via Jamf Pro Policy

1. In Jamf Pro, navigate to **Computers > Policies** and click **New**

2. In the **General** payload, configure a suitable **Display Name** and **Category**, select your desired **Trigger** for the uninstall and set your desired **Execution Frequency**<br><br>![image](https://user-images.githubusercontent.com/67438911/215104913-990470a8-a422-48b9-9e4d-720b4331c5e4.png)

3. Locate the **Files and Processes** payload and click **Configure**, then set the **Execute Command** value as **/Library/Application\ Support/DARE/Bin/uninstall**<br><br>
![image](https://user-images.githubusercontent.com/67438911/215105899-ecc31d30-7886-4c56-810c-65ff5da74ce0.png)

4. Navigate to the **Scope** tab and select your desired deployment target for the uninstall, then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/215107076-b78958a9-638c-48f9-bed8-72739f247c89.png)

## Tracking Unwanted Uninstalls

If you want to ensure you are notified when the uninstaller binary is run across your estate so that you can catch if an uninstall has been initiated by a user unexpectedly, you can utilise a Jamf Pro Smart Computer Group notification. 

This is made possible by the **DARE Update - Last Run** extension attribute.

### Creating the Smart Computer Group

_Note: Before proceeding, ensure you have uploaded the required extension attribute using the steps outlined in the [deployment wiki](https://github.com/dare-tech/dareupdate-public/wiki/Extension-Attributes). You also need to have an [integrated SMTP server](https://docs.jamf.com/10.43.0/jamf-pro/documentation/SMTP_Server_Integration.html) in Jamf Pro, as well as having [email notifications enabled](https://docs.jamf.com/10.43.0/jamf-pro/documentation/Email_Notifications.html) for your Jamf Pro user for this to work._

1. In Jamf Pro, navigate to **Computers > Smart Computer Groups**, and click **New**

2. In the **Computer Group** tab, select a suitable **Display Name** and select the **Send email notification on membership change** checkbox<br><br>
![image](https://user-images.githubusercontent.com/67438911/215109320-1d598b6e-1bbe-4879-b7a0-53096c671b1b.png)


3. In the **Criteria** tab, click **Show Advanced Criteria**, locate the **DARE Update - Last Run Result** option and click **Choose**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214913027-bf3382da-db36-476c-ba01-3c86e213d24a.png)

4. Set the operator dropdown as **like**, set the value as **Warning** and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/215109608-805c0b56-3623-46d2-bd1d-6cd42a1dfdf2.png)

With this Smart Group in place, you will be notified via email as soon as any DARE Update uninstalls occur across your estate on an ongoing basis.


