The forced update option is another feature of the DARE Update agent which can be called upon when you need to install an update for an App more urgently than the recurring [scheduled updates](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) feature offers.

This feature can be utilised when a day zero vulnerability has been identified to ensure that you can patch the affected App as quickly as possible.

You can use a basic Jamf Pro policy to mark Apps for forced updates. The DARE Update agent checks for forced update receipts on an hourly basis, and as soon as a receipt is found it takes action by either silently updating the App if it is not in use, or prompting the user to quit the App to update if it is in use.

## Marking Apps for Forced Updates

_Note: Before proceeding, ensure you have added the latest [Install or Update script](https://github.com/dare-tech/dareupdate-public/tree/main/Scripts) to your Jamf Pro environment by following the steps outlined in the [deployment wiki](https://github.com/dare-tech/dareupdate-public/wiki/Scripts#adding-the-scripts-to-jamf-pro)_

1. In Jamf Pro, navigate to **Computers > Policies** and click **New**

2. Within the **General** payload, set a suitable display name, select the **DARE Update** category, select **Recurring Check-in** as the trigger and **Once per computer** as the Execution Frequency<br><br>
![image](https://user-images.githubusercontent.com/67438911/212699221-4e54d343-ded6-4ce1-8aa6-4727c57e9e51.png)

3. Navigate to the **Scripts** payload and click **Configure**

4. Locate the **DARE Update - Install or Update** script and click **Add**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212701410-ac55d24f-631e-455d-90c6-87ae10745554.png)

5. Set the **Installation Format** in the Application Name parameter for the App you are updating (this can be found in the [App Catalog](https://dare.tech/applications/)) then set **update** as the Action parameter value. Optionally, set a custom grace period and any allowed deferrals if desired<br><br>![image](https://user-images.githubusercontent.com/67438911/212703635-720035da-16b0-4095-9462-366ff74fae2c.png)<br><br>_Note: If configuring deferrals, the update will be deferred until the next time the forced update check is called, which by default is once every hour_

6. Navigate to the **Scope** tab, configure your desired scoping target for the update and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212705951-16c5c155-1d7b-486c-91b4-bb8165e4ceab.png)<br><br>_Note: The scoping target set above is the most basic target for this type of policy and initiates a one-off patch. If desired, create a [Smart Computer Group](https://docs.jamf.com/10.40.0/jamf-pro/documentation/Smart_Groups.html) which defines computers running a specified vulnerable version of the App, then set the Execution Frequency as **Ongoing** to ensure that the known vulnerability is patched on an ongoing basis_

## User Experience

The below video outlines the user experience of a forced update when the App is in use and needs to quit.
