## Preference Key Reference

The below plist key reference is to be used for guidance when configuring custom DARE Update preferences when your MDM does not support JSON schema configuration profiles. If you are using Jamf Pro, use the [JSON Schema guide](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema) instead.

The plist structure consists of two main preference dictionaries; the [Scheduled Updates](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) preferences and the [Forced Updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates) preferences.

## Scheduled Updates

* **Dictionary**: ScheduledUpdates

* **Description**: This is the key label for the Scheduled Updates preference dictionary. The below keys are available to configure within this dictionary.

### Run Limitations

* **Dictionary**: runLimitations

* **Description**: Although the scheduled cached update check is run on a frequent basis every day, the preferences in the Run Limitations dictionary ensure that users are only prompted to install updates on a specified frequency, e.g., once every week.

| Key | Description | Example|
| ----------- | ----------- | ----------- |
| runType | Defines the method of limiting how often users should be prompted to update when updates are pending. Available values are **specifyPatchDay** to specify a day of the week to prompt users, or **specifyFrequency** to specify a recurring patch frequency. | \<key\>runType\</key\><br>\<string\>specifyPatchDay\</string\> |
| patchDay | If you configured **specifyPatchDay** as the **runType** value, use this key to configure the day of the week to prompt users. You must specify an integer, with 1 representing Sunday and 7 representing Saturday.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | Setting Thursday as the patch day:<br><br>\<key\>patchDay\</key\><br>\<integer\>5\</integer\> |
| missedUpdatePrompt | Setting this as true ensures that if a computer is offline on the defined weekly patch day, the user can be prompted to update at the next available opportunity as opposed to waiting until the next patch day. Set this as false if you prefer to ensure that prompts are only ever displayed on the configured patch day.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>missedUpdatePrompt\</key\><br>\<true/\> |
| singlePatchDayPrompt | This key helps you determine how frequently users are prompted to update on the configured patch day when they defer the update. Setting as true ensures that when a user defers the update, they won't get prompted to update until the following week on the configured patch day. If you prefer to prompt the user to update on a recurring basis on the configured patch day (by default every 3 hours), set this as false.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>singlePatchDayPrompt\</key\><br>\<true/\> |
| frequencyOption | If you configured **specifyFrequency** as the **runType** value, use this key to define how regularly users should be prompted to install pending updates.<br><br>Available values:<br>**oneDay** for daily<br>**oneWeek** for once every week<br>**twoWeeks** for once every 2 weeks<br>**threeWeeks** for once every 3 weeks<br>**fourWeeks** for once every 4 weeks<br><br>_Note: If you configured **specifyPatchDay** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>frequencyOption\</key\><br>\<string\>oneWeek\</string\> |
| singlePromptMode | This option determines how DARE Update should behave if the user defers the update. Setting as **true** will ensure that if the user defers the update, they will not get prompted to update again until the configured frequency has elapsed again, e.g., one week later. Set this as **false** if you prefer to prompt the user on a recurring basis after deferring (by default every 3 hours) until the update is installed<br><br>_Note: If you configured **specifyPatchDay** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>singlePromptMode\</key\><br>\<true/\> |