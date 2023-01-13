The final step of the deployment process is to create the required policies within Jamf Pro.

Prior to creating the policies, it is important to create a **Smart Computer Group** which defines computers that have DARE Update installed so that you can ensure the policies are scoped correctly.


## Self Service Application Updates Policy

This policy supplements the scheduled cached update prompts by allowing users to install Application updates on-demand at a time of their convenience.

**Creating the Policy**

1. In Jamf Pro, navigate to **Computers > Policies** and click **New**

2. In the **General** payload, set the display name as **DARE Update - Self Service Application Updates**, set the category as the **Application Updates** category you created in the initial steps, and set the execution frequency as **Ongoing**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212337494-21aa506a-c882-4744-8c20-37753bfe60d9.png)

3. Navigate to the **Scripts** payload and click **Configure**. Locate the **DARE Update - Install or Update** script and click **Add**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212362896-288a710b-1511-487f-8062-55d3d4768ed0.png)

4. Under the script Parameter Values, locate the **Action** parameter and enter **selfService** as the value<br><br>
![image](https://user-images.githubusercontent.com/67438911/212364454-b936ff0d-a1f9-43a5-a8c0-206c3e9c05ca.png)

5. Navigate to the **Scope** tab and click **Add** then under **Computer Groups** add the **DARE Update - Installed** Smart Computer Group you created previously<br><br>
![image](https://user-images.githubusercontent.com/67438911/212366587-82e05ef5-9295-4483-90a6-53cea5b9b7b7.png)

6. Navigate to the **Self Service** tab and check the **Make the policy available in Self Service** box<br><br>
![image](https://user-images.githubusercontent.com/67438911/212367458-0f2cabd7-eaa5-4bfa-892f-4b3bb0f6c22e.png)

7. Set the Self Service Display Name as **Application Updates**, and set the **Button Name Before Initiation** and the **Button Name After Initiation** as **Install**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212367883-4c05c18c-25e6-448f-8eb1-4d6a05c74910.png)

8. _Optional_: Set a description to display to users if desired<br><br>
![image](https://user-images.githubusercontent.com/67438911/212369621-7c5bbe1c-7a7a-452f-adb2-6821a7afe2d5.png)

9. Under the Icon section, click **Upload Icon**, then under your downloaded Github repository resources, select the **ApplicationUpdatesIcon.png** file from the **Icons** directory<br><br>
![image](https://user-images.githubusercontent.com/67438911/212370439-6f2a7813-f19a-4392-910f-ee18bef25a13.png)

10. Select the **Include the policy in the Featured category** if desired, then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212370832-f1e2762f-8832-436e-b884-c386b160ae69.png)



