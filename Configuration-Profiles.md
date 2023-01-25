# Configure and upload Configuration Profiles

There are 3 configuration profiles that must be configured and pushed out to your estate prior to the DARE Update installer being deployed.

## License Configuration Profile<br>
This stores your customer-specific access keys for DARE Update. Without this profile, your devices will be unable to connect into our Content Delivery Network to download available updates. The profile also includes some important configuration relating to the behaviour of the update framework responsible for downloading and installing updates.

**Deploying the License Configuration Profile**

1. In Jamf Pro, navigate to **Computers > Configuration Profiles** and click **Upload**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211052910-3a3543d7-ca07-43d3-8a77-ff567495d6dc.png)

2. Click **Choose File** and navigate to the downloaded Github repository resources. Under the **Configuration Profiles** directory, select the **DARE Update - License Configuration.mobileconfig** file, and click **Upload**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211054164-86499661-dac8-4592-9a25-a182b8414b3a.png)

3. Click **Remove Signature** to make the profile modifiable<br><br>
![image](https://user-images.githubusercontent.com/67438911/211055001-565745dc-2909-49e3-9f21-c2cf5cf7a3c4.png)

4. Under the general payload, add the profile to the DARE Update category you created previously<br><br>
![image](https://user-images.githubusercontent.com/67438911/211055745-ad6dc534-fb78-4d1e-aab7-156d14dcc142.png)

5. Navigate to the **Application & Custom Settings** payload and click **Upload**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211057898-28474da7-84ba-4888-86e4-6fbb6aa465bf.png)

6. Under the first Property List editor, modify the string under the **Key** preference by replacing the placeholder text with your unique Sal access key<br><br>
![image](https://user-images.githubusercontent.com/67438911/211068329-b162cca2-0406-4ca7-bc62-86583f2bb3e9.png)

7. Scroll down to the **ManagedInstalls** Property List editor, and modify the **AccessKey** string by replacing the placeholder text with your unique Access Key, and the **SecretKey** string by replacing the placeholder text with your unique Secret Access Key<br><br>
![image](https://user-images.githubusercontent.com/67438911/211070775-cee94a4a-edc4-4771-acea-afadfdce89e5.png)

8. Click **Scope** and add in your desired scope target for DARE Update, then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211071430-7e0b2cff-b698-4b94-a786-c69e658ab0dc.png)

## Pre-Approve Login Items Profile

As of macOS 13 (Ventura), users have the option to disable launch agents and daemons via the Login Items option in System Settings. DARE Update uses various Launch Agents and Daemons that need to be enabled in order to function. This profile ensures that the option to disable the DARE Update launch agents and daemons is greyed out to the user within the Login Items setting.

**Deploying the Login Items Profile**

_Note: If you already have a Smart Computer Group in Jamf Pro which defines macOS 13 and higher computers, skip to step 5_

1. In Jamf Pro, navigate to **Computers > Smart Computer Groups** and click **New**

2. Enter a relevant Display Name, e.g., "macOS 13+ Computers", then click **Criteria**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211078903-efb199ed-676b-4c62-89a2-1d3641ad6602.png)

3. Click **Add**, then click **Show Advanced Criteria**, locate the **Operating System Version** criteria and click **Choose**

4. Change the Operator to **greater than or equal** and set the value as **13.0**, then click **Save**<br><br>![image](https://user-images.githubusercontent.com/67438911/211079809-ccfdab07-be9c-4128-86b8-4960fb2d82c6.png)

5. In Jamf Pro, navigate to **Computers > Configuration Profiles** and click **Upload**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211052910-3a3543d7-ca07-43d3-8a77-ff567495d6dc.png)

6. Click **Choose File** and navigate to the downloaded Github repository resources. Under the **Configuration Profiles** directory, select the **DARE Update - Pre-Approve Login Items.mobileconfig** file, and click **Upload**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211075722-73427aa9-e382-499e-a120-2de12648e481.png)

7. Under the general payload, add the profile to the DARE Update category you created previously<br><br>
![image](https://user-images.githubusercontent.com/67438911/211055745-ad6dc534-fb78-4d1e-aab7-156d14dcc142.png)

8. Click **Scope** and set the scope target as the **macOS 13+ Computers** Smart Computer Group you created previously, then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211082204-16d59253-6b93-47fa-ba0f-401dc700e28d.png)

## DARE Update Agent Preferences

The DARE Update agent is responsible for interacting with users when there are pending updates for Apps that are in use and must quit in order to update. This profile allows you to easily fine tune the behaviour of the DARE Update agent and customise the user experience to suit your requirements. 

Some key things to consider before configuring this profile are:

* When and how often you intend to prompt users to install updates
* How many deferrals (if any) will be allowed before enforcing the updates
* When to avoid prompting users, e.g., if the user is using a particular App such as Zoom, or if the camera/screen sharing is in use

For a full overview of every preference available in this profile, see the [Custom Preferences wiki](https://github.com/dare-tech/dareupdate-public/wiki/Customising-Update-Preferences).

**Deploying the Agent Preferences Profile**

1. In Jamf Pro, navigate to **Computers > Configuration Profiles** and click **New**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211348848-755084f9-9019-4040-94d6-ec79d6cb37f4.png)

2. Within the **General** payload, give the profile a display name and add it to the **DARE Update** category<br><br>
![image](https://user-images.githubusercontent.com/67438911/211349675-e1ea8ec0-55a5-41e8-8306-70793b9b9793.png)

3. Navigate to the **Application & Custom Settings** payload, click **External Applications**, then click **Add**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211350296-d5aa8254-3dab-4248-8ddd-4d5ae32fe5be.png)

4. Under **Source**, select **Choose Source**, then select **Custom Schema** from the dropdown<br><br>![image](https://user-images.githubusercontent.com/67438911/211351764-0874d223-33b8-4eea-b1e9-27e730782c2e.png)

5. For the preference domain, paste in **com.dare.update.preferences** then click **Add Schema**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211353260-76e7cc31-dbe3-48be-a583-3135c3100b35.png)

6. Click **Upload** and navigate to the downloaded Github repository resources, then to the **Configuration Profiles > JSON Schema** directory, select the **DARE Update - Agent Preferences Schema.json** file and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211354986-0e139977-d738-4128-a84e-5314fe8e171b.png)

7. Use the [Custom Preferences wiki](https://github.com/dare-tech/dareupdate-public/wiki/Customising-Update-Preferences) to configure your desired user experience preferences for scheduled and forced updates

8. Click **Scope** and add in your desired scope target for DARE Update, then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211071430-7e0b2cff-b698-4b94-a786-c69e658ab0dc.png)

***

**Next step: [Upload Extension Attributes](https://github.com/dare-tech/dareupdate-public/wiki/Extension-Attributes)**

