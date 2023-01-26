This policy will deploy the installer for DARE Update as well as the launch daemons required to run the DARE Update agent on a schedule.

**Creating the Policy**

1. In Jamf Pro, navigate to **Computers > Policies** and click **New**

2. In the **General** payload, set the Display Name as **DARE Update - Deploy Installer**, the Category as **DARE Update**, the Trigger as **Recurring Check-in** and the Execution Frequency as **Once per computer**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212405256-963b7b7c-5156-4b46-8548-168c1545959b.png)<br><br>_Note: Alternatively, If you wish to ensure that DARE Update is installed on all computers in your estate on an ongoing basis, meaning that if a user was to remove DARE Update it would be redeployed at next check-in, set the frequency to ongoing in this step, then in step 7 ensure the scope target is set as the **DARE Update - Not Installed** Smart Computer Group you created in the previous steps_

3. Navigate to the **Packages** payload and click **Configure**. Locate and add the DARE Update installer you uploaded to Jamf Pro in the previous steps<br><br>
![image](https://user-images.githubusercontent.com/67438911/212405933-81fde57e-006c-490b-8932-ee402846bcd7.png)

4. Navigate to the **Scripts** payload and click **Configure**. Locate and add the **DARE Update - Create Launch Daemons** script you added to Jamf Pro in the previous steps<br><br>
![image](https://user-images.githubusercontent.com/67438911/212406426-d43d0bff-a8cd-42eb-b737-7f4ee4dd02b6.png)

5. _Optional_: If you want to change the run frequency of the scheduled and forced update checks from the recommended default values, you can do so at this point using the optional parameters<br><br>
![image](https://user-images.githubusercontent.com/67438911/212407140-9abffe17-376f-44db-8b2a-baead4b1d939.png)

6. Navigate to the **Maintenance** payload and click **Configure**. Ensure that the **Update Inventory** checkbox is checked<br><br>
![image](https://user-images.githubusercontent.com/67438911/212408859-fa03a2fb-59be-4958-bd95-84e430ae8284.png)

7. Navigate to the **Scope** tab and configure your desired scoping target for DARE Update (in this example we are using the **DARE Update - Not Installed** Smart Computer Group you created in the previous steps) then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212410249-ea9b1f05-5bcc-4735-944d-6135059ac505.png)<br><br>Jamf Pro will then begin to deploy DARE Update when your computers start checking in.<br><br>You can monitor the progress of the deployment using the policy logs, and the number of computers in the **DARE Update - Installed** Smart Computer Group you created in the previous steps should begin to increase<br><br>![image](https://user-images.githubusercontent.com/67438911/214835535-f9c29c92-315b-40bc-a4a0-25b52e7a0f39.png)




***

**Next Step:** [Add DARE Update Patch Titles (Optional)](https://github.com/dare-tech/dareupdate-public/wiki/Add-DARE-Patch-Management-Titles)

