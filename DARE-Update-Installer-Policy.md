This policy will deploy the installer for DARE Update as well as the launch daemons required to run the DARE Update agent on a schedule.

**Creating the Policy**

1. In Jamf Pro, navigate to **Computers > Policies** and click **New**

2. In the **General** payload, set the Display Name as **DARE Update - Deploy Installer**, the Category as **DARE Update**, the Trigger as **Recurring Check-in** and the Execution Frequency as **Once per computer**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212405256-963b7b7c-5156-4b46-8548-168c1545959b.png)<br><br>_Note: Alternatively, If you wish to ensure that DARE Update is installed on all computers in your estate on an ongoing basis, meaning that if a user was to remove DARE Update it would be redeployed at next check-in, set the frequency to ongoing in this step, then in step 7 ensure the scope target is set as the **DARE Update - Not Installed** Smart Computer Group you created in the previous steps_

3. Navigate to the **Packages** payload and click **Configure**. Locate and add the DARE Update installer you uploaded to Jamf Pro in the previous steps<br><br>
![image](https://user-images.githubusercontent.com/67438911/212405933-81fde57e-006c-490b-8932-ee402846bcd7.png)

4. Navigate to the **Scripts** payload and click **Configure**. Locate and add the **DARE Update - Post Install Configuration** script you added to Jamf Pro in the previous steps<br><br><img width="799" alt="ss5" src="https://user-images.githubusercontent.com/67438911/220467398-8f5b57de-26d3-4824-b731-550f31655619.png">

5. Add your customer-specific DARE Update Access and Secret keys into the first two parameters. This will allow DARE Update to gain access to the cloud bucket even if the license configuration profile fails to install. You may also modify how often Scheduled Updates and Forced Updates are triggered if you have a requirement to modify the default values (not recommended)<br><br><img width="922" alt="ss6" src="https://user-images.githubusercontent.com/67438911/220468179-afa2fa48-7a22-460b-919e-4b4fbe30d526.png">

6. Navigate to the **Maintenance** payload and click **Configure**. Ensure that the **Update Inventory** checkbox is checked<br><br>
![image](https://user-images.githubusercontent.com/67438911/212408859-fa03a2fb-59be-4958-bd95-84e430ae8284.png)

7. Navigate to the **Scope** tab and configure your desired scoping target for DARE Update (in this example we are using the **DARE Update - Not Installed** Smart Computer Group you created in the previous steps) then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212410249-ea9b1f05-5bcc-4735-944d-6135059ac505.png)<br><br>Jamf Pro will then begin to deploy DARE Update when your computers start checking in.<br><br>You can monitor the progress of the deployment using the policy logs, and the number of computers in the **DARE Update - Installed** Smart Computer Group you created in the previous steps should begin to increase<br><br><img width="469" alt="image" src="https://user-images.githubusercontent.com/67438911/220468436-e9adc0c3-a6e0-44b5-84f9-e15641381054.png">




***

**Next Step:** [Add DARE Update Patch Titles (Optional)](https://github.com/dare-tech/dareupdate-public/wiki/Add-DARE-Patch-Management-Titles)

