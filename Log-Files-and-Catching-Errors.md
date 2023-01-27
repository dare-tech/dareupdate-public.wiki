## Log Files

The below files are the two main log files associated with DARE Update and should be referred to during troubleshooting. If you log a support case with us relating to DARE Update, you may be asked to send a copy of both log files.

### DARE Update Agent Logs

**Path**: `/var/log/DAREUpdate.log`

**Description**: The DARE Update agent responsible for user interaction during App updates and installs writes all log output to this file. You can use this log to view every step of an update or install, including actions taken by the user and any errors encountered by the agent during the update/install. The log is stored in the `/var/log` directory to make it convenient to access via the Log Reports section in the macOS Console App.

### DARE Update Framework Logs

**Path**: `/Library/Application Support/DARE/Logs/UpdateFramework.log`

**Description**: The update framework is responsible for downloading, caching and installing updates. You may find in the DARE Update agent logs messages referring you to the Update Framework log. This is because during an update, the DARE Update agent ensures the Apps are closed and then calls the Update Framework into action in the background to install the updates. Therefore, if updates fail, you will likely find the underlying cause in this log file.

## Error Catching in Jamf Pro

Whenever there is an error during an update, the error is captured by the [DARE Update - Last Run Result](https://github.com/dare-tech/dareupdate-public/wiki/Extension-Attributes#dare-update---last-run-result) extension attribute.

Because the DARE Update agent runs a Jamf inventory update as soon as an error is flagged, the results of updates appear in Jamf Pro almost straight away. This gives you the option to be notified in realtime of any update failures across your estate by utilising a Jamf Pro Smart Computer Group.

### Creating the Error Catch Smart Group

_Note: Before proceeding, ensure you have uploaded the required extension attribute using the steps outlined in the [deployment wiki](https://github.com/dare-tech/dareupdate-public/wiki/Extension-Attributes). You also need to have an [integrated SMTP server](https://docs.jamf.com/10.43.0/jamf-pro/documentation/SMTP_Server_Integration.html) in Jamf Pro, as well as having [email notifications enabled](https://docs.jamf.com/10.43.0/jamf-pro/documentation/Email_Notifications.html) for your Jamf Pro user for this to work._

1. In Jamf Pro, navigate to **Computers > Smart Computer Groups**, and click **New**

2. In the **Computer Group** tab, select a suitable **Display Name** and select the **Send email notification on membership change** checkbox<br><br>![image](https://user-images.githubusercontent.com/67438911/214912290-39cee26b-9329-4150-8806-5dd54a98a1ee.png)

3. In the **Criteria** tab, click **Show Advanced Criteria**, locate the **DARE Update - Last Run Result** option and click **Choose**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214913027-bf3382da-db36-476c-ba01-3c86e213d24a.png)

4. Set the operator dropdown as **like**, set the value as **Error** and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214914898-15fa9191-df2a-4b59-9e57-7eba412e5404.png)

With this Smart Group in place, you will be notified via email as soon as any errors occur across your estate on an ongoing basis.

## Support

For support with any errors you encounter with DARE Update, raise a support ticket with our help desk by emailing helpdesk@dare.tech.

To help us resolve your problem as quickly as possible, please provide as much error information as possible using the methods outlined above.



