## Preference Key Reference

The below plist key reference is to be used for guidance when configuring custom DARE Update preferences when your MDM does not support JSON schema configuration profiles. If you are using Jamf Pro, use the [JSON Schema guide](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema) instead.

The plist structure consists of two main preference dictionaries; the [Scheduled Updates](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) preferences and the [Forced Updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates) preferences.

All preferences reside under the `com.dare.update.preferences` preference domain.

We recommend referring to the included [template plist](https://github.com/dare-tech/dareupdate-public/blob/main/Configuration%20Profiles/PLIST%20Template/DARE%20Update%20Preferences%20Template.plist) to get a full understanding of the structure required when configuring the preferences, then use this guide to gain an understanding of the functionality each preference offers.

## Scheduled Updates

* **Dictionary**: ScheduledUpdates

* **Description**: This is the key label for the Scheduled Updates preference dictionary. The below keys are available to configure within this dictionary.

### Scheduled Updates - Run Frequency Options Dictionary

* **Dictionary**: runFrequency

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. Although the scheduled cached update check is run on a frequent basis every day, the preferences in the Run Frequency Options dictionary ensure that users are only prompted to install updates on a specified frequency, e.g., once every week.

| Key | Description | Example|
| ----------- | ----------- | ----------- |
| runType | Defines the method of limiting how often users should be prompted to update when updates are pending. Available values are **specifyPatchDay** to specify a day of the week to prompt users, or **specifyFrequency** to specify a recurring patch frequency. | \<key\>runType\</key\><br>\<string\>specifyPatchDay\</string\> |
| frequencyOption | If you configured **specifyFrequency** as the **runType** value, use this key to define how regularly users should be prompted to install pending updates.<br><br>Available values:<br>**oneDay** for daily<br>**oneWeek** for once every week<br>**twoWeeks** for once every 2 weeks<br>**threeWeeks** for once every 3 weeks<br>**fourWeeks** for once every 4 weeks<br><br>_Note: If you configured **specifyPatchDay** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>frequencyOption\</key\><br>\<string\>oneWeek\</string\> |
| frequencyElapsedMode | This option determines how DARE Update should behave if the user defers the update.<br><br>Available values:<br><br>**singlePromptMode** - This value ensures that after users defer, they will not be prompted to update again until the configured frequency has elapsed again, e.g., one week later.<br><br>**recurringPromptMode** - Use this value to continue prompting the user to update on a recurring interval after a deferral until updates are installed. The recurring interval time period is defined using the **deferralWindow** key.<br><br>_Note: If you configured **specifyPatchDay** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>frequencyElapsedMode\</key\><br>\<string\>singlePromptMode\</string\> |
| deferralWindow | If you specified **recurringPromptMode** as the **frequencyElapsedMode** value in the last step, use this key to define a time window (in minutes) for how long the update will be deferred before the user is prompted again.<br><br>_Note: If you configured **specifyPatchDay** as the **runType** value, or if you did not specify **recurringPromptMode** as the **frequencyElapsedMode** value, this key is not applicable and will not be respected._ | \<key\>deferralWindow\</key\><br>\<integer\>60\</integer\> |
| patchDay | If you configured **specifyPatchDay** as the **runType** value, use this key to configure the day of the week to prompt users. You must specify an integer, with 1 representing Sunday and 7 representing Saturday.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | Setting Tuesday as the patch day:<br><br>\<key\>patchDay\</key\><br>\<integer\>3\</integer\> |
| missedUpdatePrompt | Setting this as true ensures that if a computer is offline on the defined weekly patch day, the user can be prompted to update at the next available opportunity as opposed to waiting until the next patch day. Set this as false if you prefer to ensure that prompts are only ever displayed on the configured patch day.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>missedUpdatePrompt\</key\><br>\<true/\> |
| patchDayFrequency | This key helps you determine how frequently users are prompted to update on the configured patch day when they defer the update.<br><br>Available values:<br><br>**singlePromptMode** - This value ensures that after users defer, they will not be prompted to update again until the next configured patch day one week later.<br><br>**recurringPromptMode** - This value will ensure users are prompted to update on a recurring interval on the configured patch day after deferring until updates are installed. The deferral window is configured using the **patchDayDeferralWindow** key<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, this key is not applicable and will not be respected._ | \<key\>patchDayFrequency\</key\><br>\<string\>singlePromptMode\</string\> |
| patchDayDeferralWindow | If you specified **recurringPromptMode** as the **patchDayFrequency** value in the last step, use this key to define a time window (in minutes) for how long the update will be deferred before the user is prompted again.<br><br>_Note: If you configured **specifyFrequency** as the **runType** value, or if you did not set **recurringPromptMode** as the **patchDayFrequency** value, this key is not applicable and will not be respected._ | \<key\>patchDayDeferralWindow\</key\><br>\<integer\>60\</integer\> |

### Scheduled Updates -  Run Limitation Options Dictionary

* **Dictionary**: runLimitations

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. This allows you to add run exclusions to the run frequency options you previously configured, allowing you to define any days or times you do not want users to be prompted to update.

| Key | Description | Example |
| ----------- | ----------- | ----------- |
| monday | Determines whether users should be prompted to update on Mondays. True enables updated prompts, false disables update prompts | \<key\>monday\</key\><br>\<true/\> |
| mondayStartTime | If you allowed updates on Mondays, use to define the time on a Monday DARE Update is permitted to start prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm.<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_| \<key\>mondayStartTime\</key\><br>\<string\>00:00\</string\> |
| mondayEndTime | If you allowed updates on Mondays, use to define the time on a Monday DARE Update should stop prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm.<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>mondayEndTime\</key\><br>\<string\>23:59\</string\> |
| tuesday | Determines whether users should be prompted to update on Tuesdays. True enables updated prompts, false disables update prompts | \<key\>tuesday\</key\><br>\<true/\> |
| tuesdayStartTime | If you allowed updates on Tuesdays, use to define the time on a Tuesday DARE Update is permitted to start prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>tuesdayStartTime\</key\><br>\<string\>00:00\</string\> |
| tuesdayEndTime | If you allowed updates on Tuesdays, use to define the time on a Tuesday DARE Update should stop prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>tuesdayEndTime\</key\><br>\<string\>23:59\</string\> |
| wednesday | Determines whether users should be prompted to update on Wednesday. True enables updated prompts, false disables update prompts | \<key\>wednesday\</key\><br>\<true/\> |
| wednesdayStartTime | If you allowed updates on Wednesdays, use to define the time on a Wednesday DARE Update is permitted to start prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>wednesdayStartTime\</key\><br>\<string\>00:00\</string\> |
| wednesdayEndTime | If you allowed updates on Wednesdays, use to define the time on a Wednesday DARE Update should stop prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>wednesdayEndTime\</key\><br>\<string\>23:59\</string\> |
| thursday | Determines whether users should be prompted to update on Thursdays. True enables updated prompts, false disables update prompts | \<key\>thursday\</key\><br>\<true/\> |
| thursdayStartTime | If you allowed updates on Thursdays, use to define the time on a Thursday DARE Update is permitted to start prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>thursdayStartTime\</key\><br>\<string\>00:00\</string\> |
| thursdayEndTime | If you allowed updates on Thursdays, use to define the time on a Thursday DARE Update should stop prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>thursdayEndTime\</key\><br>\<string\>23:59\</string\> |
| friday | Determines whether users should be prompted to update on Fridays. True enables updated prompts, false disables update prompts | \<key\>friday\</key\><br>\<true/\> |
| fridayStartTime | If you allowed updates on Fridays, use to define the time on a Friday DARE Update is permitted to start prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>fridayStartTime\</key\><br>\<string\>00:00\</string\> |
| fridayEndTime | If you allowed updates on Fridays, use to define the time on a Friday DARE Update should stop prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>fridayEndTime\</key\><br>\<string\>23:59\</string\> |
| saturday | Determines whether users should be prompted to update on Saturdays. True enables updated prompts, false disables update prompts | \<key\>saturday\</key\><br>\<true/\> |
| saturdayStartTime | If you allowed updates on Saturdays, use to define the time on a Saturday DARE Update is permitted to start prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>saturdayStartTime\</key\><br>\<string\>00:00\</string\> |
| saturdayEndTime | If you allowed updates on Saturdays, use to define the time on a Saturday DARE Update should stop prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>saturdayEndTime\</key\><br>\<string\>23:59\</string\> |
| sunday | Determines whether users should be prompted to update on Sundays. True enables updated prompts, false disables update prompts | \<key\>sunday\</key\><br>\<true/\> |
| sundayStartTime | If you allowed updates on Sundays, use to define the time on a Sunday DARE Update is permitted to start prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>sundayStartTime\</key\><br>\<string\>00:00\</string\> |
| sundayEndTime | If you allowed updates on Sundays, use to define the time on a Sunday DARE Update should stop prompting users to install pending updates. This should be in 24 hour format, e.g., 09:00 for 9am, or 21:00 for 9pm<br><br> _Note: If you want to set an exclusion time period, set the start time value as the exclusion time end, and the end time as the exclusion time start_ | \<key\>sundayEndTime\</key\><br>\<string\>23:59\</string\> |

### Scheduled Updates -  Deferral Configuration Dictionary

* **Dictionary**: deferralConfiguration

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. Use this preference dictionary to configure your desired deferral behaviour for Scheduled Updates.

| Key | Description | Example|
| ----------- | ----------- | ----------- |
| deferralOption | Use this key to define one of the below deferral options:<br><br>**specifyDeferralLimit**: Configuring a deferral limit for updates ensures that users cannot defer the update indefinitely.<br><br>**disableDeferralLimit**: Using this value will allow users to defer the update indefinitely. We recommend only using this option if you plan to create a workflow which utilises forcing the update on demand.<br><br>**disableDeferrals**: Using this value will mean that users will not be given any opportunity to defer and will instead be given a grace period to save any work before the updates are automatically installed | \<key\>deferralOption\</key\><br>\<string\>specifyDeferralLimit\</string\> |
| specifyLimit | If you configured **specifyDeferralLimit** as the **deferralOption** value, use this key to define the amount of times a user can defer an update before it installs automatically. The default value if no custom value is defined is 2 allowed deferrals | \<key\>specifyLimit\</key\><br>\<integer\>4\</integer\> |

### Scheduled Updates -  Custom Prompt Size Dictionaries

_Note: When customising prompt sizes with vertical list mode set as the App List value, DARE Update automatically adds the required height for the App list to the custom height you define. When setting your custom prompt size, first set the App List key to Horizontal, configure the prompt to fit the prompt message, then switch back to vertical list mode._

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

* **Dictionary**: customSelfServicePromptSize

* **Description**: This is a nested dictionary within the main **ScheduledUpdates** dictionary. This is an optional preference which allows you to customise the size of the prompt displayed to users when they initiate the Self Service Application Updates policy. You should only modify the prompt size if you have customised the update message and need to increase or decrease the prompt size to align with the new message. If you are using the default update messages, the correct prompt size is pre-configured, so this preference can be ignored.

| Key | Description | Example |
| ----------- | ----------- | ----------- |
| promptHeight | The height in points of the prompt | \<key\>promptHeight\</key\><br>\<integer\>330\</integer\> |
| promptWidth | The width in points of the prompt | \<key\>promptWidth\</key\><br>\<integer\>640\</integer\> |

### Scheduled Updates - Main Dictionary Keys

* **Description**: The remainder of the keys outlined below all reside directly in the Scheduled Updates dictionary. All of the remaining keys are optional but it is recommended that you refer to each preference and configure accordingly to help improve the user experience.

| Key | Description | Example |
| ----------- | ----------- | ----------- |
| appListType | Determines how to display the list of Apps when there are multiple pending App updates. Apps can either be displayed in a vertical scrollable list beneath the prompt message, or displayed horizontally as part of the prompt message. When using the horizontal list option, the list is stored in the appList [variable](https://github.com/dare-tech/dareupdate-public/wiki/Custom-Prompt-Text-Variable-Reference) | Vertical list:<br>\<key\>appListType\</key\><br>\<string\>vertical\</string\><br><br>Horizontal list:<br>\<key\>appListType\</key\><br>\<string\>horizontal\</string\> |
| refreshInterval | The amount of time in seconds the user prompts refresh. The prompts require a refresh to pull focus if the user swipes away to ignore the prompt and ensures they either select defer or update. The default value is 20 seconds. The minimum allowed value is 10 seconds | \<key\>refreshInterval\</key\><br>\<integer\>30\</integer\> |
| acceptableAppBundleIDs | Application Bundle IDs specified in this array will prevent DARE Update from prompting users to update if the App(s) are identified as being active in the foreground (You can specify one or more Bundle IDs). To get Bundle IDs, enter the following in terminal (replacing Safari with the relevant App): defaults read /Applications/Safari.app/Contents/Info.plist CFBundleIdentifier | \<key\>acceptableAppBundleIDs\</key\><br>\<array\><br>  \<string\>us.zoom.xos\</string\><br>  \<string\>com.apple.iWork.Keynote\</string\><br>\</array\> |
| acceptableCameraUsage | Setting this value as **true** will prevent DARE Update from prompting users if the camera is in use.<br><br>_Note: Apple Silicon Macs running macOS 12 (Monterey) do not accurately report camera usage, therefore this setting will be ignored. Upgrading to macOS 13 (Ventura) will resolve this issue for Apple Silicon Macs._ | \<key\>acceptableCameraUsage\</key\><br>\<true/\> |
| acceptableScreenSharing | Setting this value as **true** will prevent DARE Update from prompting users if Screen Sharing is in use.| \<key\>acceptableScreenSharing\</key\><br>\<true/\> |
| performLogoutUpdates | By default, DARE Update will perform all updates regardless of whether the update requires a Log Out. To have DARE Update only prompt users when no Log Out is required, set this option as false (not recommended) | \<key\>performLogoutUpdates\</key\><br>\<true/\> |
| updateProgressOverlayIcon | An icon overlay on prompt shown during the App updates. The overlay is displayed on the bottom right of the main icon, which on this prompt is the App icon. Possible values are paths to a valid .png, .jpg or .icns file, or use the selfService variable for the Jamf Self Service icon | \<key\>updateProgressOverlayIcon\</key\><br>\<string\>selfService\</string\> |
| gracePeriodMinutes | The amount of time in minutes a user is given to save work before updates are installed automatically when there are no remaining deferrals. The default value is 15 minutes | \<key\>gracePeriodMinutes\</key\><br>\<integer\>30\</integer\> |
| customIcon | A custom icon to be displayed on the update prompts. The default icon is the Self Service icon | \<key\>customIcon\</key\><br>\<string\>/usr/local/images/CustomIcon.png\</string\> |
| initialPromptOverlayIcon | An icon overlay on the initial update prompts. The overlay is displayed on the bottom right of the main icon. Possible values are paths to a valid .png, .jpg or .icns file, or use the selfService variable for the Jamf Self Service icon | \<key\>initialPromptOverlayIcon\</key\><br>\<string\>/usr/local/images/CustomIcon.png\</string\> |
| singleAppTitle | A custom title to be displayed on the user prompts when there is 1 pending App update | \<key\>singleAppTitle\</key\><br>\<string\>Important Update Available\</string\> |
| multipleAppsTitle | A custom title to be displayed on the user prompts when there is more than 1 pending App update | \<key\>multipleAppsTitle\</key\><br>\<string\>Important Updates Available\</string\> |
| singleInitialQuitPromptMessage | A custom message displayed on the initial prompt shown when there is 1 pending App update and the App can quit to update. This prompt offers the option to defer update | \<key\>singleInitialQuitPromptMessage\</key\><br>\<string\>appName must quit to install a pending update. Please save your work and click update\</string\> |
| multipleInitialQuitPromptMessage | A custom message displayed on the initial prompt shown when there is multiple pending App updates and the Apps can quit to update. This prompt offers the option to defer update | \<key\>multipleInitialQuitPromptMessage\</key\><br>\<string\>The Apps listed below must quit to install a pending update. Please save your work and click update\</string\> |
| singleSelfServiceQuitMessage | A custom message displayed on the prompt shown when a user initiates Self Service updates and there is 1 pending App update that requires the App to quit | \<key\>singleSelfServiceQuitMessage\</key\><br>\<string\>appName must quit to install a pending update. Please save your work and click update\</string\>|
| multipleSelfServiceQuitMessage | A custom message displayed on the prompt shown when a user initiates Self Service updates and there are multiple pending App updates that require the Apps to quit | \<key\>multipleInitialQuitPromptMessage\</key\><br>\<string\>The Apps listed below must quit to install a pending update. Please save your work and click update\</string\> |
| singleAppGracePeriodQuitMessage | A custom message displayed on the grace period prompt shown when there is 1 pending update and the App can quit to update. This prompt displays when there are no deferrals configured or remaining | \<key\>singleAppGracePeriodQuitMessage\</key\><br>\<string\>appName must quit to install a pending update. You have no remaining deferrals. Please save your work and click update\</string\> |
| multipleAppGracePeriodQuitMessage | A custom message displayed on the grace period prompt shown when there are multiple pending updates and the Apps can quit to update. This prompt displays when there are no deferrals configured or remaining. The Apps which require an update will be listed below this message | \<key\>multipleAppGracePeriodQuitMessage\</key\><br>\<string\>The Apps listed below must quit to install a pending update. You have no deferrals remaining. Please save your work and click update\</string\> |
| singleInitialLogOutPromptMessage | A custom message displayed on the initial prompt shown when there is 1 pending App update and the App requires a Log Out to update. This prompt offers the option to Defer or Log out | \<key\>singleInitialLogOutPromptMessage\</key\><br>\<string\>appName requires a Log Out to install a pending update. Please save your work and click update\</string\> |
| multipleInitialLogOutPromptMessage | A custom message displayed on the initial prompt shown when there are multiple pending App updates and one or more Apps require a Log Out to update. This prompt offers the option to Defer or Log Out | \<key\>multipleInitialLogOutPromptMessage\</key\><br>\<string\>The Apps listed below require a Log Out to install a pending update. Please save your work and click update\</string\> |
| singleSelfServiceLogOutMessage | A custom message displayed on the prompt shown when a user initiates Self Service updates and there is 1 pending App update that requires a Log Out to update | \<key\>singleSelfServiceLogOutMessage\</key\><br>\<string\>appName requires a Log Out to install a pending update. Please save your work and click update\</string\> |
| multipleSelfServiceLogOutMessage | A custom message displayed on the prompt shown when a user initiates Self Service updates and there are one or more Apps that require a Log Out to update | \<key\>multipleSelfServiceLogOutMessage\</key\><br>\<string\>The Apps listed below require a Log Out to install a pending update. Please save your work and click update\</string\> |
| singleAppGracePeriodLogOutMessage | A custom message displayed on the grace period prompt shown when there is one pending update and the App requires a Log Out update. This prompt displays when there are no deferrals configured or remaining | \<key\>singleAppGracePeriodLogOutMessage\</key\><br>\<string\>appName requires a Log Out to install a pending update. You have no deferrals remaining. Please save your work and click update\</string\> |
| multipleAppGracePeriodLogOutMessage | A custom message displayed on the grace period prompt shown when there are multiple pending updates and one or more Apps require a Log Out to update. This prompt displays when there are no deferrals configured or remaining | \<key\>multipleInitialLogOutPromptMessage\</key\><br>\<string\>The Apps listed below require a Log Out to install pending updates. You have no deferrals remaining. Please save your work and click update\</string\> |
| customDeferButton | A custom Defer button displayed on prompts where deferrals are allowed | \<key\>customDeferButton\</key\><br>\<string\>Snooze\</string\> |
| customSkipButton | A custom Skip button label displayed on the Self Service update prompts that allows users to back out of installing updates without affecting deferrals | \<key\>customSkipButton\</key\><br>\<string\>Later\</string\> |
| customUpdateButton | A custom Update button label displayed on prompts where Apps can quit to update | \<key\>customUpdateButton\</key\><br>\<string\>Update Now\</string\> |
| customLogOutButton | A custom Log Out button label displayed on prompts where Apps require a Log Out to update | \<key\>customLogOutButton\</key\><br>\<string\>Log Out Now\</string\> |
| updateProgressPosition | The position on the screen of the prompt which displays the progress of an App-quit update. The default position is top right.<br><br>**Possible Values:**<br>topright<br>right<br>bottomright<br>topleft<br>left<br>bottomleft<br>top<br>center/centre<br>bottom | \<key\>updateProgressPosition\</key\><br>\<string\>topright\</string\> |
| updateProgressPrompt | Determines whether the update progress prompt is enabled, and if so, whether it is always on top during quit updates.<br><br>**Available Values:**<br><br>**noFocusPrompt** shows an update progress prompt, but ensures that other Apps can pull focus over the prompt.<br><br>**focusPrompt** ensures that the progress prompt pulls focus over any other running Application (not recommended)<br><br>**noPrompt** ensures no progress prompt is displayed unless the user attempts to launch an App that is being updated | \<key\> updateProgressPrompt\</key\><br>\<string\>noFocusPrompt\</string\> |
| displayCompletePrompt | Determines whether a prompt is displayed to the user to inform them that the updates are complete. The prompt will inherit the same window position as the update progress prompt. The default value is true | \<key\>displayCompletePrompt\</key\><br>\<true/\> |

## Forced Updates

* **Dictionary**: ForcedUpdates

* **Description**: This is the key label for the Forced Updates preference dictionary. There are fewer preferences available to configure in the Forced Update dictionary than listed above in the Scheduled Updates dictionary. This is partly because deferral and grace period options for forced updates are configured when [marking Apps for forced updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates#marking-apps-for-forced-updates), and partly because less functionality is required for forced updates.

### Forced Updates - Preference Keys

* **Description**: The keys outlined below all reside directly in the Forced Updates dictionary. 

| Key | Description | Example |
| ----------- | ----------- | ----------- |
| refreshInterval | The amount of time in seconds the user prompts refresh. The prompts require a refresh to pull focus if the user swipes away to ignore the prompt and ensures they either select defer or update. The default value is 20 seconds. The minimum allowed value is 10 seconds | \<key\>refreshInterval\</key\><br>\<integer\>30\</integer\> |
| acceptableAppBundleIDs | Application Bundle IDs specified in this array will prevent DARE Update from prompting users to update if the App(s) are identified as being active in the foreground (You can specify one or more Bundle IDs). To get Bundle IDs, enter the following in terminal (replacing Safari with the relevant App): defaults read /Applications/Safari.app/Contents/Info.plist CFBundleIdentifier | \<key\>acceptableAppBundleIDs\</key\><br>\<array\><br>  \<string\>us.zoom.xos\</string\><br>  \<string\>com.apple.iWork.Keynote\</string\><br>\</array\> |
| acceptableCameraUsage | Setting this value as **true** will prevent DARE Update from prompting users if the camera is in use.<br><br>_Note: Apple Silicon Macs running macOS 12 (Monterey) do not accurately report camera usage, therefore this setting will be ignored. Upgrading to macOS 13 (Ventura) will resolve this issue for Apple Silicon Macs._ | \<key\>acceptableCameraUsage\</key\><br>\<true/\> |
| acceptableScreenSharing | Setting this value as **true** will prevent DARE Update from prompting users if Screen Sharing is in use.| \<key\>acceptableScreenSharing\</key\><br>\<true/\> |
| performLogoutUpdates | By default, DARE Update will perform all updates regardless of whether the update requires a Log Out. To have DARE Update only prompt users when no Log Out is required, set this option as false (not recommended) | \<key\>performLogoutUpdates\</key\><br>\<true/\> |
| gracePeriodMinutes | The amount of time in minutes a user is given to save work before updates are installed automatically when there are no remaining deferrals. The default value is 15 minutes | \<key\>gracePeriodMinutes\</key\><br>\<integer\>30\</integer\> |
| customIcon | A custom icon to be displayed on the update prompts. The default icon is the Self Service icon | \<key\>customIcon\</key\><br>\<string\>/usr/local/images/CustomIcon.png\</string\> |
| initialPromptOverlayIcon | An icon overlay on the initial update prompts. The overlay is displayed on the bottom right of the main icon. Possible values are paths to a valid .png, .jpg or .icns file, or use the selfService variable for the Jamf Self Service icon | \<key\>initialPromptOverlayIcon\</key\><br>\<string\>/usr/local/images/CustomIcon.png\</string\> |
| updateProgressOverlayIcon | An icon overlay on prompt shown during the App updates. The overlay is displayed on the bottom right of the main icon, which on this prompt is the App icon. Possible values are paths to a valid .png, .jpg or .icns file, or use the selfService variable for the Jamf Self Service icon | \<key\>updateProgressOverlayIcon\</key\><br>\<string\>selfService\</string\> |
| customTitle | A custom title to be displayed on the forced update prompts | \<key\>customTitle\</key\><br>\<string\>Important Update Available\</string\> |
| initialQuitPromptMessage | A custom message displayed on the initial forced update prompt shown when the App can quit to update. This prompt offers the option to defer update | \<key\>initialQuitPromptMessage\</key\><br>\<string\>appName must quit to install a pending update. Please save your work and click update\</string\> |
| gracePeriodQuitPromptMessage | A custom message displayed on the grace period update prompt shown when the App can quit to update. This prompt displays when there are no deferrals configured or remaining | \<key\>gracePeriodQuitPromptMessage\</key\><br>\<string\>appName must quit to install a pending update. You have no remaining deferrals. Please save your work and click update\</string\> |
| initialLogOutPromptMessage | A custom message displayed on the initial forced update prompt shown when the App requires a Log Out to update. This prompt offers the option to Defer or Log out | \<key\>initialLogOutPromptMessage\</key\><br>\<string\>appName requires a Log Out to install a pending update. Please save your work and click update\</string\> |
| gracePeriodLogOutPromptMessage | A custom message displayed on the grace period update prompt shown when the App requires a Log Out update. This prompt displays when there are no deferrals configured or remaining | \<key\>gracePeriodLogOutPromptMessage\</key\><br>\<string\>appName requires a Log Out to install a pending update. You have no deferrals remaining. Please save your work and click update\</string\> |
| customDeferButton | A custom Defer button displayed on prompts where deferrals are allowed | \<key\>customDeferButton\</key\><br>\<string\>Snooze\</string\> |
| customUpdateButton | A custom Update button label displayed on prompts where Apps can quit to update | \<key\>customUpdateButton\</key\><br>\<string\>Update Now\</string\> |
| customLogOutButton | A custom Log Out button label displayed on prompts where Apps require a Log Out to update | \<key\>customLogOutButton\</key\><br>\<string\>Log Out Now\</string\> |
| updateProgressPosition | The position on the screen of the prompt which displays the progress of an App-quit update. The default position is top right.<br><br>**Possible Values:**<br>topright<br>right<br>bottomright<br>topleft<br>left<br>bottomleft<br>top<br>center/centre<br>bottom | \<key\>updateProgressPosition\</key\><br>\<string\>topright\</string\> |
| updateProgressFocus | Determines whether the quit update progress prompt is always on top during quit updates. **True** makes the prompt appear on top of any other Apps, **False** will allow other apps to be on top of the progress prompt. | \<key\>updateProgressFocus\</key\><br>\<false/\> |
| displayCompletePrompt | Determines whether a prompt is displayed to the user to inform them that the updates are complete. The prompt will inherit the same window position as the update progress prompt. The default value is true | \<key\>displayCompletePrompt\</key\><br>\<true/\> |

### Forced Updates - Custom Prompt Size Dictionaries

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



