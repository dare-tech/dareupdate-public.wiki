This policy is responsible for deploying the DARE Update installer via Jamf Pro to your desired computers.

**Creating the Policy**

1. In Jamf Pro, navigate to **Computers > Policies** and click **New**

2. In the **General** payload, set the Display Name as **DARE Update - Deploy Installer**, the Category as **DARE Update**, the Trigger as **Recurring Check-in** and the Execution Frequency as **Once per computer**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212405256-963b7b7c-5156-4b46-8548-168c1545959b.png)<br><br>_Note: Alternatively, If you wish to ensure that DARE Update is installed on all computers in your estate on an ongoing basis, meaning that if a user was to remove DARE Update it would be redeployed at next check-in, set the frequency to ongoing in this step, then in step 9 ensure the scope target is set as the **DARE Update - Not Installed** Smart Computer Group you created in the previous steps_

3. Navigate to the **Scripts** payload and click **Configure**. Locate and add the **DARE Update - Deployment and Config** script you added to Jamf Pro in the previous steps<br><br><img width="857" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/40059036-3c9d-4c3f-95f3-98bcd572ac14">

4. Add your customer-specific Access key to parameter 4 and your Secret Key to parameter 5. This will allow DARE Update to gain access to the cloud bucket even if the license configuration profile fails to install<br><br><img width="865" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/92c5172c-6d9b-4e18-a6f1-14ad7671c413">

5. **Optional (not recommended):** If you wish to alter how frequently DARE Update runs from the default value of 15 minutes, use parameter 6 to specify your desired interval in minutes. We recommend that you leave this parameter blank and only change the run frequency if you have a specific requirement to do so.

6. **Optional:** If you prefer to deploy a specific version of DARE Update as opposed to deploying the latest version via the script, set the  parameter 7 value as 0. You can then add your desired PKG installer version to this policy by utilising the Packages payload. You can find historical 6.0+ versions of DARE Update on the Github [releases page](https://github.com/dare-tech/dareupdate-public/releases)

7. **Optional (not recommended):** To disable PKG verification for the DARE Update installer, set the parameter 8 value as 0

8. Navigate to the **Maintenance** payload and click **Configure**. Ensure that the **Update Inventory** checkbox is checked<br><br>
![image](https://user-images.githubusercontent.com/67438911/212408859-fa03a2fb-59be-4958-bd95-84e430ae8284.png)

9. Navigate to the **Scope** tab and configure your desired scoping target for DARE Update (in this example we are using the **DARE Update - Not Installed** Smart Computer Group you created in the previous steps) then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212410249-ea9b1f05-5bcc-4735-944d-6135059ac505.png)<br><br>Jamf Pro will then begin to deploy DARE Update when your computers start checking in.<br><br>You can monitor the progress of the deployment using the policy logs, and the number of computers in the **DARE Update - Installed** Smart Computer Group you created in the previous steps should begin to increase<br><br><img width="469" alt="image" src="https://user-images.githubusercontent.com/67438911/220468436-e9adc0c3-a6e0-44b5-84f9-e15641381054.png">




***

**Next Step:** [Add DARE Update Patch Titles (Optional)](https://github.com/dare-tech/dareupdate-public/wiki/Add-DARE-Patch-Management-Titles)

