It is important to be able to identify whether computers have DARE Update installed for the purpose of scoping policies.

Before creating any policies, ensure the below Smart Computer Groups are configured and ready to be added as scope targets.

## **Creating the Smart Computer Groups**

## DARE Update - Installed

1. In Jamf Pro, navigate to **Computers > Smart Computer Groups**, and click **New**

2. In the **Computer Group** tab, enter **DARE Update - Installed** as the **Display Name**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212333754-b02a42a8-2c09-4538-a74a-97cc50e60e7f.png)

3. In the **Criteria** tab, click **Add**, click **Show Advanced Criteria**, locate the **DARE Update - Installation Status** criteria option and click **Choose**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212332117-f8a5904a-d4c3-42c5-89c8-fabaad5229da.png)

4. In the **Value** text field, type **Installed** and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212372920-a29967aa-8806-4c0b-8a75-72708f375e90.png)

## DARE Update - Not Installed

1. Repeat steps 1-3 from the **DARE Update - Installed** instructions, setting the Display Name in step 2 as **DARE Update - Not Installed**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212372491-93a93106-0a74-4892-ad59-6b00c32197b0.png)

2. In the **Value** text field, type **Not Installed** and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212373209-2e9484cf-98ec-4a64-bb2a-1662b483b3b8.png)

***

**Next Step: [Create the Self Service policy](https://github.com/dare-tech/dareupdate-public/wiki/Self-Service-Policy)**
