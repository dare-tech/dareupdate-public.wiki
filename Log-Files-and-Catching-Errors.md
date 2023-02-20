## Log Files

The below files are the two main log files associated with DARE Update and should be referred to during troubleshooting. If you log a support case with us relating to DARE Update, you may be asked to send a copy of both log files.

### DARE Update Agent Logs

**Path**: `/var/log/DAREUpdate.log`

**Description**: This log stores all information outputted by the DARE Update agent, from informational output to any errors encountered. Generally speaking, this should be the only log you need to refer to when troubleshooting. 

The update framework has a separate dedicated log file which it writes all events to, however whenever the DARE Update agent runs an update or an install via the update framework, all relevant log information is collected from the update framework log and included in the agent log. This saves you from having to look through multiple logs when troubleshooting.

The image below demonstrates log output that may be seen during a failed App install. The highlighted text is from the update framework log, everything else is output from the DARE Update agent.

![image](https://user-images.githubusercontent.com/67438911/220142018-c12a2f09-2246-4a84-b351-eb19f2457af9.png)

The log is stored in the `/var/log` directory to make it convenient to access via the Log Reports section in the macOS Console App.

### DARE Update Framework Logs

**Path**: `/Library/Application Support/DARE/Logs/UpdateFramework.log`

**Description**: The update framework is responsible for downloading, caching and installing updates. This occurs on a recurring hourly basis as well as when called upon by the DARE Update agent. You can use this log to view full verbose information relating to every action the update framework takes on an ongoing basis.

Errors, warnings etc are also outputted to their own dedicated logs (errors.log, warnings.log etc) to make different types of log messages easier to find than filtering through the main update framework log.

## User-facing Errors

Whenever the DARE Update agent runs, it first completes a series of error checks and will only proceed if no errors were encountered.

The two user-initiated features of DARE Update (Self Service Updates and Application Installs) will display an error to the user if they are unable to execute due to an error. Below is an example of a user-facing error:

<img width="555" alt="image" src="https://user-images.githubusercontent.com/67438911/220153109-34f5e171-4eb2-4963-ae26-e20844cd321c.png">

The error prompt includes a relevant error code, allowing the end user to pass the error code to the administrator to easily identify the cause of the issue without needing to look through log files.

Use the below error code reference table to determine the cause and fix for the error.

| Error Code | Cause | Remediation|
| ----------- | ----------- | ----------- |
| DU001 | Another instance of DARE Update was running for 2 minutes or longer when the update/install was initiated | Attempt the update/install again after 2-3 minutes, and if the issue persists refer to the DARE Update log. If the update framework is downloading updates, verify that the internet connection is not experiencing issues that may cause the download to take longer than expected. If there is no recent output in the DARE Update log, restart the computer to clear the stuck DARE Update process and try again. |
| DU002 | The install/update was initiated on an unsupported computer | Upgrade the macOS version to at least macOS Big Sur, then reinstall DARE Update |
| DU003 | No license information was found | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) to license DARE Update, and verify that the profile is scoped and successfully installed on the computer, then run DARE Update again. |
| DU004 | An invalid cloud bucket was defined in the license configuration | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the SoftwareRepoURL key is not amended from the default value in the template license profile. |
| DU005| Invalid cloud bucket region specified in the license configuration | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the Region key is not amended from the default value in the template license profile. |
| DU006 | No access key was defined in the license configuration | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the AccessKey key is populated with your customer-specific Access Key. If you do not have this key, contact helpdesk@dare.tech |
| DU007 | No secret key was defined in the license configuration | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the SecretKey key is populated with your customer-specific Secret Key. If you do not have this key, contact helpdesk@dare.tech |
| DU008 | The server URL in the update framework middleware does not match the server defined in the license configuration. | Reinstall DARE Update. If the issue persists, raise a support request by contacting helpdesk@dare.tech. |
| DU009 | The update framework middleware was not found | Reinstall DARE Update. If the issue persists, raise a support request by contacting helpdesk@dare.tech. |
| DU010 | The update framework directory was not defined in the license configuration and not found locally | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the ManagedInstallDir key is not amended from the default value in the template license profile. |
| DU011 | The update framework log file was not defined in the license configuration and not found locally | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the LogFile key is not amended from the default value in the template license profile. |
| DU012 | No internet connection detected | Connect the computer to the internet and run DARE Update again |
| DU013 | The Application data is unreachable and no cached Application data was found. This may occur if there are DARE Update service outages and there was an error creating the local fallback cache | Raise a support ticket by contacting helpdesk@dare.tech and reference this error code |
| DU014 | Both the access and secret keys are defined in the license configuration profile, but are not valid access and secret keys | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the SecretKey and AccessKey keys are populated with your customer-specific secret and access keys. If you do not have these keys, contact helpdesk@dare.tech |
| DU015 | An invalid access key was defined in the license configuration | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the AccessKey key is populated with your customer-specific access key. If you do not have this key, contact helpdesk@dare.tech |
| DU016 | An invalid secret key was defined in the license configuration | Use the [license configuration wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#license-configuration-profile) as a guide, ensuring that the SecretKey key is populated with your customer-specific secret key. If you do not have this key, contact helpdesk@dare.tech|
| DU017 | The update framework directory does not exist | Reinstall DARE Update and try again. If the issue persists, raise a support case by contacting helpdesk@dare.tech |
| DU018 | The DARE Update user interface was not found locally | Reinstall DARE Update and try again. If the issue persists, raise a support case by contacting helpdesk@dare.tech |
| DU019 | The update framework binary was not found locally | Reinstall DARE Update and try again. If the issue persists, raise a support case by contacting helpdesk@dare.tech |
| DU020 | The cloud bucket is not accessible | Ensure that the time and date setting on the computer is correct. Clock skews can cause the cloud bucket to reject the connection, therefore if the computer has an incorrect date and time set it must be corrected before retrying. If the issue persists, this may be due to an outage. In this case, raise a support case by contacting helpdesk@dare.tech. |
| DU021 | One or more of the components that the DARE Update agent relies on does not exist and could not be created | Reinstall DARE Update and try again. If the issue persists, raise a support case by contacting helpdesk@dare.tech |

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



