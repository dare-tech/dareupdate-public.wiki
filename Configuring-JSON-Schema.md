In this section we'll cover the most important options in the JSON schema that should be configured during deployment.

Before proceeding, ensure you have uploaded the JSON schema to your Jamf Pro environment using the steps outlined in the [deployment wiki](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles#dare-update-agent-preferences).

The JSON schema has two main arrays of preferences; the Scheduled Update preferences and the Forced Update preferences.

<img width="398" alt="image" src="https://user-images.githubusercontent.com/67438911/212994480-9bcd12da-e44e-44db-9710-1a2631d50c9a.png">
<br><br>
Most keys are identical across the two arrays with some subtle differences.

# Scheduled Update Preferences

Note: The first two preference dictionaries (Run Limitations and Deferral Options) are required and configured by default. For the rest of the preferences, change the dropdown from **Not Configured** to **Configured** to configure the preferences.

![image](https://user-images.githubusercontent.com/67438911/213165956-4efdada6-8afd-4e1c-b8e4-a50f382f0832.png)

## Run Limitations

Although the scheduled cached update check is run on a frequent basis every day, the preferences in the Run Limitations dictionary ensure that users are only prompted to install updates on a specified frequency, e.g., once every week.

First, use the **Run Limitation Option** dropdown to define a method of frequently prompting users to update. 

![image](https://user-images.githubusercontent.com/67438911/213170885-9b512941-21ce-4016-a5ce-5a28a760e323.png)

* **Specify Patch Day**: Select this option if you want to specify a day of each week to prompt users if they have pending updates, e.g., every Thursday.

* **Specify Patch Frequency**: Select this option if you prefer not to tie the updates to a specified weekday and instead run updates on a recurring frequency, e.g., once every day, once every week etc.

When you select one of these two options, preferences that relate to each option automatically populate.

![RunLimitations](https://user-images.githubusercontent.com/67438911/213180240-b823d2ac-7b79-40d9-8f02-9eb483f9b19f.gif)

* **Specify Patch Day Preferences**

     * **Patch Day**: Use this dropdown to select a day of the week to prompt users to update when updates are pending<br>
![image](https://user-images.githubusercontent.com/67438911/213172260-ba1e9f1a-c5ad-4884-a799-e2c251aa549f.png)

     * **Missed Update Prompts**: Selecting this option ensures that if a computer is offline on the defined weekly patch day, the user can be prompted to update at the next available opportunity as opposed to waiting until the next patch day. Leave this unchecked if you prefer to ensure that prompts are only ever displayed on the configured patch day<br>
![image](https://user-images.githubusercontent.com/67438911/213181393-863b54df-1723-4fe6-a3e0-f3e122ef15e6.png)

     * **Single Patch Day Prompt**: This option helps you determine how frequently users are prompted to update on the configured patch day when they defer the update. Checking this option ensures that when a user defers the update, they won't get prompted to update until the following week on the configured patch day. If you prefer to prompt the user to update on a recurring basis on the configured patch day (by default every 3 hours), leave this option unchecked<br>
![image](https://user-images.githubusercontent.com/67438911/213182885-fbf2eaf9-271c-4de5-856e-2d8dc4c8a5b2.png)

* **Specify Patch Frequency Preferences**

     * **Frequency to prompt users**: Use this dropdown to select how often frequently you want to prompt users to update<br>
![image](https://user-images.githubusercontent.com/67438911/213183883-c6e32cfc-9edc-404b-b441-016b62f79de1.png)

     * **Single Prompt Mode**: This option determines how DARE Update should behave if the user defers the update. Leave this option checked will ensure that if the user defers the update, they will not get prompted to update again until the configured frequency has elapsed again, e.g., one week later. Leave this unchecked if you prefer to prompt the user on a recurring basis after deferring (by default every 3 hours) until the update is installed<br>
![image](https://user-images.githubusercontent.com/67438911/213184590-a3d64c9e-cc9b-4cbb-8dae-3c8a5c24cdab.png)

## Deferral Options

Use this preference dictionary to configure your desired deferral behaviour.

* **Select a Deferral Option**<br>
![image](https://user-images.githubusercontent.com/67438911/213185384-6ddf1631-ffc9-4ae5-8121-f361e08421c2.png)


     * **Specify Deferral Limit**: Configuring a deferral limit for updates ensures that users cannot defer the update indefinitely. The deferral limit you configure here is how many times the user will be allowed to defer the update before being forced to install the update. Use the **Deferral Limit** field to specify your desired deferral limit<br>
![image](https://user-images.githubusercontent.com/67438911/213187536-fe8cec1a-f156-41be-a86c-c851d9f8c471.png)

     * **Disable Deferral Limit**: Selecting this option will allow users to defer the update with no limit before being forced to update. We recommend only using this option if you plan to create a workflow which utilises forcing the update on demand<br>
![image](https://user-images.githubusercontent.com/67438911/213188376-863ade99-08cf-4801-bfea-26b4f2312d65.png)

     * **Disable Deferrals**: Selecting this option will mean that users will not be given any opportunity to defer and will instead be given a grace period to save any work before the updates are automatically installed<br>
![image](https://user-images.githubusercontent.com/67438911/213188627-2b634a52-4ac1-4d9c-8759-c579f3304735.png)

## Grace Period in Minutes



