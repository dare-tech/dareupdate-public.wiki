In this section we'll cover every preference available in the JSON schema configuration profile.

Before proceeding, ensure you have uploaded the JSON schema to your Jamf Pro environment using the steps outlined in the [deployment wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#dare-update-agent-preferences).

The JSON schema profile is comprised of three main preference dictionaries; the General Options, the [Scheduled Update](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) options and the [Forced Update](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates) options.

<img width="307" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/a05efd89-beef-464a-80ab-a2e3b41e552f"><br>

The scheduled and forced update options have identical preference keys that serve the same purpose for the scheduled and forced update mechanisms respectively, although the forced update options require fewer preferences. This is partly because deferrals and grace periods for forced updates are configured on a per-app basis when you [mark apps for forced updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates#marking-apps-for-forced-updates), and partly because there is slightly less functionality required in the forced update feature.

# JSON Preference Key Guide

Note: Throughout the JSON schema profile preferences, some preferences are configured by default and others are not configured. Simply change the dropdown from **Not Configured** to **Configured** to configure the preferences that by default are not enabled.

![image](https://user-images.githubusercontent.com/67438911/213165956-4efdada6-8afd-4e1c-b8e4-a50f382f0832.png)

## Allow Hourly Update Attempts

**Preference Dictionary:** General Options

**Description:** By default, DARE Update attempts to install updates silently for Apps that are not in use once every hour. To disable these background update attempts, uncheck this option (not recommended). If you wish to disable all updates, this is the first of two settings that need to be unchecked, the second being the **Allow Recurring Update Prompts** option.

<img width="602" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/837c13ee-e60d-4c3b-a72e-196dd710a4e7">

## Allow Recurring Update Prompts

**Preference Dictionary:** General Options

**Description:** By default, DARE Update prompts users to quit Apps that need to update on a regular recurring interval which can be configured in the Scheduled Update Options. If you wish to disable the recurring scheduled update prompts and only attempt to install updates silently when Apps are not in use, uncheck this option and check the **Allow Hourly Update Attempts** option only. If you wish to disable all updates, this is the second of two settings that need to be unchecked along with the **Allow Hourly Update Attempts** option.

<img width="594" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/f0cedad7-c824-4254-94e1-556703d3c667">

## Automatic Self Updates

**Preference Dictionary:** General Options

**Description:** By default, DARE Update will update itself when new major and point releases are available. If you wish to disable this and either stay on a specific DARE Update version, or push out updates for DARE Update manually, uncheck this option.

<img width="590" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/1a40b2bf-9b01-40b2-b438-1c1a1d9cabab">

## Allowed Installs

**Preference Dictionary:** General Options

**Description:** By default, all Apps within the DARE Update App catalog are available for installs. If you prefer to limit which Apps can be installed by DARE Update, specify the Apps you wish to allow in this array. You can specify as many unique identifiers as you wish, using the App Catalog unique identifiers for each App.

_Note: If you wish to allow installs for all Apps within the catalog with the exception of a select few Apps, skip configuring this setting and use the Excluded Installs setting. If you specify an App in this list which is also in the Excluded App Installs list, the exclusion will override this setting_

In the below example, only Zoom, Google Chrome and Microsoft Excel are allowed installs and any other App installs will not be allowed via DARE Update.

<img width="350" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/5ce30aab-5f61-4af5-b9c1-c46ab6e4f8ec">

## Excluded Installs

**Preference Dictionary:** General Options

**Description:** By default, all Apps within the DARE Update App catalog are available for installs. If you wish to allow installs for all Apps in the catalog with the exception of only a few Apps, specify the Apps you wish to exclude in this array. You can specify as many unique App identifiers as you wish, using the App Catalog unique identifiers for each App.

_Note: If you wish to only allow installs for some specific Apps within our catalog, skip this setting and instead use the Allowed Installs setting to create your allowed installations list. If you specify an App exclusion which is also in the Allowed Installs list, only the exclusion will be respected_

In the below example, all Apps in the catalog can be installed by DARE Update with the exception of WhatsApp and Facebook Messenger.

<img width="340" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/31ee7ad3-6177-4f15-8d56-2501cefe7be9">

## Allowed Updates

**Preference Dictionary:** General Options

**Description:** By default, all Apps within the DARE Update App catalog will be updated if installed. If you prefer to limit which Apps can be updated by DARE Update, specify the Apps you wish to allow in this array. You can specify as many unique identifiers as you wish, using the App Catalog unique identifiers for each App.

_Note: If you wish to allow updates for all Apps within the catalog with the exception of a select few Apps, skip configuring this setting and use the Excluded Updates setting. If you specify an App in this list which is also in the Excluded Updates list, the exclusion will override this setting_

In the below example, DARE Update will only update Zoom, Google Chrome and Microsoft Excel and all other Apps will be ignored.

<img width="351" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/65e69443-7dda-430d-a667-a4f5868bc343">

## Excluded Updates

**Preference Dictionary:** General Options

**Description:** By default, all Apps within the DARE Update App catalog will be updated if installed. If you wish to allow updates for all Apps in the catalog with the exception of only a few Apps, specify the Apps you wish to allow in this array. You can specify as many unique App identifiers as you wish, using the App Catalog unique identifiers for each App.

_Note: If you wish to only allow updates for some specific Apps within our catalog, skip this setting and instead use the Allowed Updates setting to create your allowed update list. If you specify an exclusion App below which is also in the Allowed App Updates list, only the exclusion will be respected_

In the below example, all Apps within the App catalog will be updated by DARE Update if installed, with the exception of Jamf Connect and Cato Client.

<img width="337" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/6ec8ad78-523c-4fa9-822d-6fa01293d9a8">

## Run Frequency Options

**Preference Dictionary:** Scheduled Update Options

**Description:** Although the scheduled cached update check is run on a frequent basis every day, the preferences in the Run Frequency Options dictionary ensure that users are only prompted to install updates on a specified frequency, e.g., once every week.

First, use the **Run Frequency Option** dropdown to define a method of frequently prompting users to update. 

![image](https://user-images.githubusercontent.com/67438911/220175119-b2a7860f-e533-4aca-8b36-b0084ffdccc7.png)

* **Specify Patch Frequency**: Select this option if you prefer not to tie the updates to a specified weekday and instead run updates on a recurring frequency, e.g., once every day, once every week etc.

* **Specify Recurring Patch Day**: Select this option if you want to specify a day of each week to prompt users if they have pending updates, e.g., every Tuesday.

When you select one of these two options, preferences that relate to each option automatically populate.

![FrequencyPrefs](https://user-images.githubusercontent.com/67438911/220172305-9bcd93ff-871b-4219-81f4-f36c50273d68.gif)

* **Specify Patch Frequency Preferences**

     * **Frequency to prompt users**: Use this dropdown to select how often you want to prompt users to update<br>
![image](https://user-images.githubusercontent.com/67438911/213183883-c6e32cfc-9edc-404b-b441-016b62f79de1.png)

     * **Frequency Elapsed Behaviour**: This dropdown determines how DARE Update should behave if the user defers the update. Selecting the Single Prompt Mode option will ensure that if the user defers the update, they will not get prompted to update again until the configured frequency has elapsed again, e.g., one week later. Alternatively, select Recurring Prompt Mode if you prefer to prompt the user on a recurring basis after deferring until the update is installed.<br>
![image](https://user-images.githubusercontent.com/67438911/220173831-d32c5498-2d7e-4fc6-aca9-84cb84778be4.png)<br>
When selecting Recurring Prompt Mode, the **Recurring Prompt Mode Deferral Window (Patch Frequency)** field appears and allows you to define a minimum deferral period in minutes.<br>
![image](https://user-images.githubusercontent.com/67438911/220173653-cabda1eb-8129-4fb4-bf11-3e03e59cc75f.png)

* **Specify Patch Day Preferences**

     * **Patch Day**: Use this dropdown to select a day of the week to prompt users to update when updates are pending<br>
![image](https://user-images.githubusercontent.com/67438911/220174182-f7e55580-d9c8-41b0-a4a5-c8602311b095.png)

     * **Missed Update Prompts**: Selecting this option ensures that if a computer is offline on the defined weekly patch day, the user can be prompted to update at the next available opportunity as opposed to waiting until the next patch day. Leave this unchecked if you prefer to ensure that prompts are only ever displayed on the configured patch day<br>
![image](https://user-images.githubusercontent.com/67438911/213181393-863b54df-1723-4fe6-a3e0-f3e122ef15e6.png)

     * **Patch Day Prompt Frequency**: This dropdown helps you determine how frequently users are prompted to update on the configured patch day when they defer an update. Selecting the Single Prompt Mode option ensures that when a user defers the update, they won't get prompted to update until the following week on the configured patch day. If you prefer to prompt the user to update on a recurring basis on the configured patch day, select the Recurring Prompt Mode option<br>
![image](https://user-images.githubusercontent.com/67438911/220174520-bac82671-2a85-4a44-b615-611e79adb5fc.png)<br>
When selecting Recurring Prompt Mode, the **Recurring Prompt Mode Deferral Window (Patch Day)** field appears and allows you to define a minimum deferral period in minutes.<br>
![image](https://user-images.githubusercontent.com/67438911/220174627-92380a86-25b9-4337-8ec9-99bb595c1221.png)

Note: If DARE Update finds no preferences configuration profile, the default behaviour is to prompt users to update **once every week** with **single prompt mode** enabled. 

## Run Limitation Options

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** You can use the Run Limitation Options dictionary to apply exclusions to the frequency options you previously configured for Scheduled Updates. The same options are also available in the Forced Updates dictionary to allow you to limit when DARE Update is permitted to prompt users to update any Apps that have been marked for forced updates. 

A checkbox is available and by default ticked for each day of the week. If there is a particular day of the week you want to ensure update prompts are never displayed to the user, simply uncheck the box next to the day. This is useful when using the **Specify Patch Frequency** option, or when specifying a patch day with the **Missed Update Prompts** option checked.

![image](https://user-images.githubusercontent.com/67438911/220178292-b4123668-b5d6-4d96-836c-119f80e54e36.png)

_Note: If you have specified a weekly patch day, and that patch day is then unchecked in the run limitation options, the run limitation for that day will be ignored and the user will still be prompted to update on the configured patch day._

Each day also offers the option to define an allowed update time window. Selecting an allowed time window means that whenever DARE Update runs outside of that window, update prompts will be skipped and DARE Update will exit with no further action.

By default, the start time is 12.00am and the end time is 11.59pm, but you can easily change this on a per-day basis by modifying the values in the fields. 

In the below example, update prompts are only allowed between 9am and 5pm on Tuesdays:<br>
![image](https://user-images.githubusercontent.com/67438911/220179284-ef55d0e1-241d-4057-9ef9-0084405bbba8.png)

If you want to define an exclusion time window, e.g., do not prompt between 2pm and 4pm but allow prompts for the rest of the day, simply reverse the timestamps as shown below:<br>
![image](https://user-images.githubusercontent.com/67438911/220179445-1d86bb3a-c707-449b-940a-7b3dd64bf367.png)


## Deferral Options

**Preference Dictionary:** Scheduled Update Options

**Description:** Use this preference dictionary to configure your desired deferral behaviour.

_Note: This preference is unique to the Scheduled Update Options dictionary. Deferral options for Forced Updates are configured when [marking Apps for forced updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates#marking-apps-for-forced-updates)._

* **Select a Deferral Option**<br>
![image](https://user-images.githubusercontent.com/67438911/213185384-6ddf1631-ffc9-4ae5-8121-f361e08421c2.png)


     * **Specify Deferral Limit**: Configuring a deferral limit for updates ensures that users cannot defer the update indefinitely. The deferral limit you configure here is how many times the user will be allowed to defer the update before being forced to install the update. Use the **Deferral Limit** field to specify your desired deferral limit<br>
![image](https://user-images.githubusercontent.com/67438911/213187536-fe8cec1a-f156-41be-a86c-c851d9f8c471.png)

     * **Disable Deferral Limit**: Selecting this option will allow users to defer the update indefinitely. We recommend only using this option if you plan to create a workflow which utilises forcing the update on demand<br>
![image](https://user-images.githubusercontent.com/67438911/213188376-863ade99-08cf-4801-bfea-26b4f2312d65.png)

     * **Disable Deferrals**: Selecting this option will mean that users will not be given any opportunity to defer and will instead be given a grace period to save any work before the updates are automatically installed<br>
![image](https://user-images.githubusercontent.com/67438911/213188627-2b634a52-4ac1-4d9c-8759-c579f3304735.png)

## Grace Period in Minutes

**Preference Dictionary:** Scheduled Update Options

**Description:** This is the amount of time in minutes a user is given to save work before updates install automatically when deferrals are either not available or not configured. By default this value is 15 minutes, therefore you only need to configure this preference if you wish to decrease or increase the default grace period.

![image](https://user-images.githubusercontent.com/67438911/213219321-f2e0e8a2-f36f-4b95-b329-1825ed6b0042.png)

_Note: This preference is unique to the Scheduled Update Options dictionary. The grace period for Forced Updates is configured when [marking Apps for forced updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates#marking-apps-for-forced-updates)._

## Custom Icon

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** By default, the icon displayed on the left hand side of the update prompts is your Jamf Self Service icon for scheduled updates, and the App icon for forced updates.

![image](https://user-images.githubusercontent.com/67438911/213224264-11224012-31fa-4922-9dd3-5052d8af3ba6.png)

If you wish to change this to a different image, specify the path of an image to use in this field.

![image](https://user-images.githubusercontent.com/67438911/213221711-e624758f-a5df-441d-9dcf-a155a507f9f0.png)

## Initial Prompt Icon Overlay

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Configuring this option allows you to overlay a second icon on the bottom right corner of the main icon. By default no icon overlay is configured, but you can specify a valid .png, .jpg or .icns file here to add one. To use the Jamf Self Service icon as the overlayed icon, type in **selfService**

The below example demonstrates this feature using an alert icon:

![image](https://user-images.githubusercontent.com/67438911/213227936-64eb8a31-d36b-470b-a617-78dc03963c3d.png)

![image](https://user-images.githubusercontent.com/67438911/213229375-095be123-a818-43cb-91c3-c2fa3525eabc.png)

## Custom Prompt Sizes

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** The following prompt sizes can be customised via unique preference keys:
* **Custom Initial Prompt Size** - The prompt shown when deferrals are available (Available in the Scheduled and Forced Updates dictionaries)
* **Custom Grace Period Prompt Size** - The prompt shown when deferrals are not available or not configured (Available in the Scheduled and Forced Updates dictionaries)
*  **Custom Self Service Prompt Size** - The prompt shown when a user initiated the Self Service Application Updates policy (Available in the Scheduled Update Options dictionary)

The default size of the update prompts is preconfigured to provide enough space to display the default update prompt text. If you choose to change the default prompt text, you may find the prompt size becomes either too small or too large. If the prompt is too large you will notice a lot of white space, if the prompt is too small you will notice that you need to scroll to read all of the text.

To remediate this, use the custom prompt size preferences listed above to adjust the size of various prompts displayed to users.

**Important:** When using [Vertical List Mode](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema#app-list-type) as the app list option, DARE Update automatically adds on the required prompt height to your custom prompt height to allow enough space for the App list to be shown beneath the prompt message. When configuring your custom prompt size, first switch the [App List Type](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema#app-list-type) to the **Horizontal List** option, and ensure your prompt message fits perfectly into the custom prompt size. Once you are happy with the size, change the App list type back to **Vertical List Mode**.

![image](https://user-images.githubusercontent.com/67438911/213230188-b1ecf7af-699e-4ea3-a8a2-f798b2669c17.png)


## Custom Single App Title

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to customise the default title shown on any update prompt when there is 1 pending App update. You can define the name of the App using the **appName** variable.

![image](https://user-images.githubusercontent.com/67438911/213235359-0ff42fac-81a5-43c9-a1ba-06efeb816695.png)

_Note: In the Forced Update Options dictionary, this preference is labelled **Custom Title**. This is because forced updates are always performed on a per-App basis, so all forced update prompts relate to a single App._

## Custom Multiple Apps Title

**Preference Dictionary:** Scheduled Update Options

**Description:** Use this preference to customise the default title shown on any update prompt when more than one App updates are pending.

![image](https://user-images.githubusercontent.com/67438911/213237216-9272e072-89a4-4242-8652-73b5558257b1.png)

_Note: This preference is only present in the Scheduled Update Options dictionary. This is because forced updates are always performed on a per-App basis, therefore all forced update prompts relate to a single App._

## Custom Prompt Messages

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** If you choose to customise the default text displayed on the update prompts, there are a number of different prompts which relate to different scenarios that need to be modified. 

The scenarios that require unique prompts are:

* Single Apps vs Multiple Apps requiring an update
* Deferrals are available vs not available/not configured
* Updates require Apps to quit to update vs updates require a Log Out to update

When customising prompt text, ensure that you customise the text on each of the keys outlined below:

* **Keys relating to custom text on prompts shown when Apps need to quit to update**

    * **Single App Initial Quit Prompt Message**: This message will be displayed on the prompt shown when there is 1 pending App update and deferrals are available

    * **Multiple Apps Initial Quit Prompt Message**: This message will be displayed on the prompt shown when there are multiple App updates pending and deferrals are available

    * **Single App Self Service Quit Prompt Message**: This message will be displayed on the prompt shown when a user initiates the Self Service Application Updates policy and there is 1 pending App update which requires a quit

    * **Multiple App Self Service Quit Prompt Message**: This message will be displayed on the prompt shown when a user initiates the Self Service Application Updates policy and there are multiple pending App updates which require a quit

    * **Single App Grace Period Quit Prompt Message**: This message will be displayed on the prompt shown when there is 1 pending App update and deferrals are either not available or not configured

    * **Multiple Apps Grace Period Quit Prompt Message**: This message will be displayed on the prompt shown when there are multiple App updates pending and deferrals are either not available or not configured<br><br><img width="409" alt="image" src="https://user-images.githubusercontent.com/67438911/220209031-8e7e397f-448e-4288-ad5f-10541f4b6f4a.png">


* **Keys relating to custom text on prompts shown when Apps require a Log Out to update**

    * **Single App Initial Log Out Prompt Message**: This message will be displayed on the prompt shown when there is 1 pending App update and deferrals are available

    * **Multiple Apps Initial Log Out Prompt Message**: This message will be displayed on the prompt shown when there are multiple App updates pending and deferrals are available

    * **Single App Self Service Log Out Prompt Message**: This message will be displayed on the prompt shown when a user initiates the Self Service Application Updates policy and there is 1 pending App update which requires a Log Out

    * **Multiple App Self Service Log Out Prompt Message**: This message will be displayed on the prompt shown when a user initiates the Self Service Application Updates policy and there are multiple pending App updates which require a Log Out

    * **Single App Grace Period Log Out Prompt Message**: This message will be displayed on the prompt shown when there is 1 pending App update and deferrals are either not available or not configured

    * **Multiple Apps Grace Period Log Out Prompt Message**: This message will be displayed on the prompt shown when there are multiple App updates pending and deferrals are either not available or not configured<br><br><img width="426" alt="image" src="https://user-images.githubusercontent.com/67438911/220209253-b3f09154-1097-4aee-86e2-710369c82480.png">


When customising the text for update prompts, variables can be utilised to include information such as deferral information, App names, button labels etc. For all variables available, see the [Custom Message Variables wiki](https://github.com/dare-tech/dareupdate-public/wiki/Custom-Prompt-Text-Variable-Reference).

_Note: When configuring custom forced update messages, the single and multiple App options are not present. This is because forced updates are run on an individual App basis, so the prompts are always single App prompts_

## Custom Defer Button

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to change the label on the button used to defer updates

![image](https://user-images.githubusercontent.com/67438911/213246343-19d930c5-f2cb-46a2-87b9-886136b6f004.png)

## Custom Self Service Skip Button

**Preference Dictionary:** Scheduled Update Options

**Description:** Use this preference to change the label on the button used to skip updates if a user decides to back out of the update after initiating the Self Service Application Updates policy

![image](https://user-images.githubusercontent.com/67438911/220188363-c8cc5592-15c4-468a-88f3-f238641b182e.png)

## Custom Update Button

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to change the label on the button used to run updates

![image](https://user-images.githubusercontent.com/67438911/213246550-b6d8dcc0-0361-46be-999b-5c3400523830.png)

## Custom Log Out Button

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to change the label on the button used to initialise a Log Out when Apps require a Log Out to update

![image](https://user-images.githubusercontent.com/67438911/213247064-d8364d21-7499-49bf-87b2-9126e9475e7c.png)

## App List Type

**Preference Dictionary:** Scheduled Update Options

**Description:** This preference determines how to list Apps that have pending updates on the update prompts displayed to the user. 

![image](https://user-images.githubusercontent.com/67438911/213251717-0921c93e-4fc4-415b-9cb1-905258e9ae3c.png)

* **Vertical List**: This is the default setting. When configured, Apps will be displayed at the bottom of the prompt in a vertical scrollable list along with their icon and the pending version that will be installed by the update:<br><br>![VerticalList](https://user-images.githubusercontent.com/67438911/213251562-5af25714-7f38-416a-84c5-146a75aac0bc.gif)

* **Horizontal List**: Select this option if you prefer to display Apps in a basic comma separated list:<br><br><img width="537" alt="image" src="https://user-images.githubusercontent.com/67438911/213253043-c6bfcaf2-037f-4abe-9d05-8505bc775ad1.png">

_Note: This preference is only available in the Scheduled Updates array. This is because Forced Updates are performed on a per-App basis and therefore do not contain App lists_

## Prompt Refresh Interval

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** This is the length of time in seconds that the update prompts pull focus. Without the prompts regularly pulling focus, it is easy for the user to swipe away and ignore the update prompt without choosing to either defer or update.

The default value is 20 seconds. If you find this too aggressive, you can change the value to suit your needs. The minimum allowed value is 10 seconds.

![image](https://user-images.githubusercontent.com/67438911/213254139-99000d32-ef18-40dd-96ff-429f0cd39025.png)

## Do Not Disturb Applications

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to define any Apps which if detected as being in the foreground will cause the update prompt to skip. It is recommended that you configure this preference and add any video conferencing or presentation software used across your estate. This will ensure that users don't get prompted to update whilst on a conference call or when presenting.

To define an App, you must first get the bundle identifier of the App. To do so, paste the following command into Terminal on a macOS computer that has the App installed, replacing "zoom.us.app" with the name of the App you want to define:

`defaults read /Applications/zoom.us.app/Contents/Info.plist CFBundleIdentifier`

Press enter, then copy the resulting bundle identifier to your clipboard and paste it into the **Do Not Disturb Application Bundle ID** preference. You can add as many App bundle identifiers as you require by clicking the **Add Do Not Disturb Application Bundle ID** button.

![image](https://user-images.githubusercontent.com/67438911/213271559-a7c36e71-0963-43b2-97fe-2e1dd950f326.png)

## Do Not Disturb Camera Usage

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to ensure that if the camera is detected as being actively in use, the update will be skipped. We recommend setting this as True to ensure that users are not interrupted whilst on conference calls.

![image](https://user-images.githubusercontent.com/67438911/213273782-9dd7e768-8c11-4af8-8790-4a9c6227f5a0.png)

_Note: Apple Silicon Macs running prior to macOS 13 Ventura will not respect this setting. This is due to a macOS bug relating to Apple Silicon which has been resolved starting with macOS 13. To resolve this issue for Apple Silicon Macs, upgrade to macOS 13 Ventura._

## Do Not Disturb Screen Sharing

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to ensure that if screen sharing is detected as being actively in use, the update will be skipped. We recommend setting this as True to ensure that users are not interrupted whilst sharing their screen on conference calls or whilst recording their screen.

![image](https://user-images.githubusercontent.com/67438911/213284048-de258e3e-d1d8-4ad7-adec-229aea00c886.png)

## Perform Logout Updates

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to determine whether updates that require a Log Out will be ignored. By default this is set as true, meaning users will be prompted to Log Out if an update requires it. If you prefer to ignore Log Out updates and only run updates which require the App to temporarily quit, select false (not recommended).

![image](https://user-images.githubusercontent.com/67438911/213284529-15a6a491-4765-4383-8479-9ae867ee8323.png)

Note: To see which Apps require a Log Out to update, refer to the **Logout Required** column in the [App Catalog](https://dare.tech/zappl/#appcatalog).

## Quit Update Progress Position

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** The update progress prompt is the small prompt that contains an update progress bar and information around the update whilst the update is running.

![UpdateProgress](https://user-images.githubusercontent.com/67438911/213308072-70688b4a-2341-41f9-8d2e-fb69482d9ff9.gif)

The default position of this prompt is the top right corner of the screen. This position can be modified using the dropdown within this preference.

![image](https://user-images.githubusercontent.com/67438911/213285470-e52153ec-e1ea-4a19-a749-cca10c659946.png)

## Update Progress Prompt Behaviour

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** This dropdown determines whether to display an update progress prompt during updates, and if so, determines whether the update progress prompt takes focus over other Apps whilst updates are running. 

The default value is **Prompt without focus**. This option shows an update progress prompt during updates, but ensures that other Apps can pull focus over the prompt. With this option selected, the only time the prompt pulls focus is if a user attempts to open an App that is being updated. 

**Prompt with focus** ensures that the update progress prompt always takes priority over any other Apps the user is using during updates (not recommended).

**Don't Show a prompt** ensures no update progress prompt is displayed, but a reminder prompt will be displayed to the user if they attempt to open an app which is being updated.

![image](https://user-images.githubusercontent.com/67438911/220180253-c4e409d6-9b21-4cea-ad13-7b562e51e03f.png)

## Update Progress Prompt Overlay Icon

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to add an overlay icon to the update progress prompts. When updates are running, the main icon displayed is the icon for the App currently being updated. The overlay icon will be displayed on the bottom right corner of the App icon.

You can specify either a path to a valid .png, .jpg or .icns file, or use the selfService variable for the Jamf Self Service icon.

![image](https://user-images.githubusercontent.com/67438911/213288020-a8e02e25-95a7-41cc-b2d9-a73dde48a17d.png)

<img width="498" alt="image" src="https://user-images.githubusercontent.com/67438911/213308734-c61fa8df-d0a4-4772-bfc5-f050ca5188f2.png">

## Display Complete Message

**Preference Dictionary:** Scheduled Update Options & Forced Update Options

**Description:** Use this preference to determine whether a prompt should be displayed to the user once all updates have installed. The complete message prompt is the same size as the update progress prompt and inherits the same screen position.

The prompt asks the user if they want to relaunch the Apps that were updated. If the user selects nothing after 20 seconds, the prompt will disappear and Apps will not relaunch.

<img width="503" alt="image" src="https://user-images.githubusercontent.com/67438911/213308585-8d2671dc-e3a4-4c0b-bf56-f7fe0ef3c6ba.png">

To ensure this prompt is displayed to the user when updates are complete, set this as true, or alternatively to disable the prompt set this as false.

![image](https://user-images.githubusercontent.com/67438911/213289092-78494578-c5e8-4695-8fc3-56621b07bdde.png)


