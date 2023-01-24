## Preference Key Reference

The below plist key reference is to be used for guidance when configuring custom DARE Update preferences when your MDM does not support JSON schema configuration profiles. If you are using Jamf Pro, use the [JSON Schema guide](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema) instead.

The plist structure consists of two main preference dictionaries; the [Scheduled Updates](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) preferences and the [Forced Updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates) preferences.

## Scheduled Updates

* **Dictionary**: ScheduledUpdates

* **Description**: This is the key label for the Scheduled Updates preference dictionary. The below keys are available to configure within this dictionary.

### Run Limitations Dictionary

* **Dictionary**: runLimitations

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. Although the scheduled cached update check is run on a frequent basis every day, the preferences in the Run Limitations dictionary ensure that users are only prompted to install updates on a specified frequency, e.g., once every week.

| Key | Description | Example|
| ----------- | ----------- | ----------- |
| runType | Defines the method of limiting how often users should be prompted to update when updates are pending. Available values are **specifyPatchDay** to specify a day of the week to prompt users, or **specifyFrequency** to specify a recurring patch frequency. | \<key\>runType\</key\><br>\<string\>specifyPatchDay\</string\> |
| patchDay | If you configured **specifyPatchDay** as the **runType** value, use this key to configure the day of the week to prompt users. You must specify an integer, with 1 representing Sunday and 7 representing Saturday.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | Setting Thursday as the patch day:<br><br>\<key\>patchDay\</key\><br>\<integer\>5\</integer\> |
| missedUpdatePrompt | Setting this as true ensures that if a computer is offline on the defined weekly patch day, the user can be prompted to update at the next available opportunity as opposed to waiting until the next patch day. Set this as false if you prefer to ensure that prompts are only ever displayed on the configured patch day.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>missedUpdatePrompt\</key\><br>\<true/\> |
| singlePatchDayPrompt | This key helps you determine how frequently users are prompted to update on the configured patch day when they defer the update. Setting as true ensures that when a user defers the update, they won't get prompted to update until the following week on the configured patch day. If you prefer to prompt the user to update on a recurring basis on the configured patch day (by default every 3 hours), set this as false.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>singlePatchDayPrompt\</key\><br>\<true/\> |
| frequencyOption | If you configured **specifyFrequency** as the **runType** value, use this key to define how regularly users should be prompted to install pending updates.<br><br>Available values:<br>**oneDay** for daily<br>**oneWeek** for once every week<br>**twoWeeks** for once every 2 weeks<br>**threeWeeks** for once every 3 weeks<br>**fourWeeks** for once every 4 weeks<br><br>_Note: If you configured **specifyPatchDay** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>frequencyOption\</key\><br>\<string\>oneWeek\</string\> |
| singlePromptMode | This option determines how DARE Update should behave if the user defers the update. Setting as **true** will ensure that if the user defers the update, they will not get prompted to update again until the configured frequency has elapsed again, e.g., one week later. Set this as **false** if you prefer to prompt the user on a recurring basis after deferring (by default every 3 hours) until the update is installed<br><br>_Note: If you configured **specifyPatchDay** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>singlePromptMode\</key\><br>\<true/\> |

### Deferral Configuration Dictionary

* **Dictionary**: deferralConfiguration

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. Use this preference dictionary to configure your desired deferral behaviour for Scheduled Updates.

| Key | Description | Example|
| ----------- | ----------- | ----------- |
| deferralOption | Use this key to define one of the below deferral options:<br><br>**specifyDeferralLimit**: Configuring a deferral limit for updates ensures that users cannot defer the update indefinitely.<br><br>**disableDeferralLimit**: Using this value will allow users to defer the update indefinitely. We recommend only using this option if you plan to create a workflow which utilises forcing the update on demand.<br><br>**disableDeferrals**: Using this value will mean that users will not be given any opportunity to defer and will instead be given a grace period to save any work before the updates are automatically installed | \<key\>deferralOption\</key\><br>\<string\>specifyDeferralLimit\</string\> |
| specifyLimit | If you configured **specifyDeferralLimit** as the **deferralOption** value, use this key to define the amount of times a user can defer an update before it installs automatically. The default value if no custom value is defined is 2 allowed deferrals | \<key\>specifyLimit\</key\><br>\<integer\>4\</integer\> |

### Custom Prompt Size Dictionaries

* **Dictionary**: customInitialPromptSize

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. This is an optional preference which allows you to customise the size of the prompts displayed to users when updates are pending and deferrals are configured and available. You should only modify the prompt size if you have customised the update message and need to increase or decrease the prompt size to align with the new message. If you are using the default update messages, the correct prompt size is pre-configured, so this preference can be ignored.

| Key | Description | Example |
| ----------- | ----------- | ----------- |
| promptHeight | The height in points of the prompt | \<key\>promptHeight\</key\><br>\<integer\>330\</integer\> |
| promptWidth | The width in points of the prompt | \<key\>promptWidth\</key\><br>\<integer\>640\</integer\> |

* **Dictionary**: customGracePromptSize

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. This is an optional preference which allows you to customise the size of the prompt displayed to users when updates are pending and deferrals are either not configured or not available. You should only modify the prompt size if you have customised the update message and need to increase or decrease the prompt size to align with the new message. If you are using the default update messages, the correct prompt size is pre-configured, so this preference can be ignored.

| Key | Description | Example |
| ----------- | ----------- | ----------- |
| promptHeight | The height in points of the prompt | \<key\>promptHeight\</key\><br>\<integer\>330\</integer\> |
| promptWidth | The width in points of the prompt | \<key\>promptWidth\</key\><br>\<integer\>640\</integer\> |

## Scheduled Update Dictionary Keys

* **Description**: The remainder of the keys outlined below all reside directly in the Scheduled Updates dictionary. All of the remaining keys are optional but it is recommended that you refer to each preference and configure accordingly to help improve the user experience.

| Key | Description | Example |
| ----------- | ----------- | ----------- |
| appListType | Determines how to display the list of Apps when there are multiple pending App updates. Apps can either be displayed in a vertical scrollable list beneath the prompt message, or displayed horizontally as part of the prompt message. When using the horizontal list option, the list is stored in the appList [variable](https://github.com/dare-tech/dareupdate-public/wiki/Custom-Prompt-Text-Variable-Reference) | Vertical list:<br>\<key\>appListType\</key\><br>\<string\>vertical\</string\><br><br>Horizontal list:<br>\<key\>appListType\</key\><br>\<string\>horizontal\</string\> |
| refreshInterval | The amount of time in seconds the user prompts refresh. The prompts require a refresh to pull focus if the user swipes away to ignore the prompt and ensures they either select defer or update. The default value is 20 seconds. The minimum allowed value is 10 seconds | \<key\>refreshInterval\</key\><br>\<integer\>30\</integer\> |
| acceptableAppBundleIDs | Application Bundle IDs specified in this array will prevent DARE Update from prompting users to update if the App(s) are identified as being active in the foreground (You can specify one or more Bundle IDs). To get Bundle IDs, enter the following in terminal (replacing Safari with the relevant App): defaults read /Applications/Safari.app/Contents/Info.plist CFBundleIdentifier | \<key\>acceptableAppBundleIDs\</key\><br>\<array\><br>  \<string\>us.zoom.xos\</string\><br>  \<string\>com.apple.iWork.Keynote\</string\><br>\</array\> |