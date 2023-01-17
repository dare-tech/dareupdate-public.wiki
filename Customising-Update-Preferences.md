When you deploy DARE Update, two launch daemons are created on the client machine. The first daemon is responsible for regularly running the [scheduled cached update check](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) command line option included in the agent, the other is responsible for regularly calling the agent to check for Apps that have been marked for [forced updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates).

When these two command line options are called upon, the agent immediately checks for and applies any configured custom preferences. If no preferences are found, the default preference for each available key is used.

The appearance and behaviour of the update prompts displayed to the user for each feature can be heavily customised to suit your needs and provide the best user experience possible.

The recommended method of deploying these preferences is via the JSON schema configuration profile. This provides an easy to configure graphical user interface which includes full descriptions for each preference key as you configure them. 

_Note: If your MDM does not support JSON schema configuration profiles, you can deploy a custom XML profile using some of the included templates as well as this wiki as a reference point. If your MDM does not support custom XML profiles, you can deploy a custom .plist file to `/Library/Preferences/com.dare.update.preferences.plist`._

## Configuring the JSON Schema

In this section we'll cover some of the most important preference keys included in the schema and how to configure them. Click here for the full preference key reference.

Before you proceed, ensure you have added the JSON schema to Jamf Pro using the steps outlined in the [deployment wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#dare-update-agent-preferences).

### Scheduled Update Preferences

The scheduled update preferences are used to customise the behaviour and appearance of the prompts displayed to users when there are pending cached updates that could not install silently.

![image](https://user-images.githubusercontent.com/67438911/212898061-d3dc0c85-d862-451e-bba7-ca20dc9d506c.png)

We recommend reviewing and configuring at least the preference keys highlighted below when deploying DARE Update.

## 1. Deferral Options
Use the dropdown to select your desired update deferral behaviour.<br><br>
![image](https://user-images.githubusercontent.com/67438911/212900269-2bbacae5-3ae9-4a1d-8a1f-9763d6515092.png)<br><br>The default option is **Specify Deferral Limit** with a deferral limit of 2. After all deferrals are used, the user is displayed a grace period timer before the update installs automatically.<br><br>**Disable Deferral Limit** allows the user to defer the updates with no limit. This option is ideal if you plan to call the grace period timer manually at a specific time.<br><br>**Disable Deferrals** offers no option for the user to defer the update and instead displays a grace period timer before the update installs automatically.<br><br>

2. **Run Limitations**<br><br>These settings limit how often the user is prompted to update. Although the launch daemon runs the scheduled update flag on a daily recurring basis, the agent evaluates whether enough time has elapsed since the last user prompt based on the settings you configure here before prompting the user again.<br><br>Use the **Run Limitation Option** dropdown to select a desired option for limiting how often users are prompted to update.<br><br>
![image](https://user-images.githubusercontent.com/67438911/212911245-aec5f4e3-e6b5-430f-b7fb-c70311f00b29.png)<br><br>
**Specify Patch Day** allows you to se


## Preference Key Reference

### Scheduled Updates

| JSON Schema Name      | Key | Description | Example|
| -----------        | ----------- | ----------- | ----------- |
| JSON Name here | xmlKeyHere | This is an example of a description of what the<br>key does. This key is used to configure etc etc | \<key\>exampleKey\</key\><br>\<string\>exampleString\</string\> |






