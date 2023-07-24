## Automatic Updates

By default, DARE Update automatically updates itself whenever a new version is available. The update is a silent background install with no user interaction required.

When new major releases of DARE Update are available, customers are notified in advance with an email outlining any significant changes that affect user experience. 

## Updating Manually

If you prefer to update DARE Update manually instead of allowing automatic updates, you first need to disable automatic updates for DARE Update by unchecking the option for self updates under the General Options section of the [custom preferences profile](https://github.com/dare-tech/dareupdate-public/wiki/Customising-Update-Preferences)

**Manually Updating DARE Update**

_Note: Before proceeding, ensure you have added the DARE Update patch title source using the steps outlined in [this wiki](https://github.com/dare-tech/dareupdate-public/wiki/Add-DARE-Patch-Management-Titles), and add DARE Update from the list of available titles_

1. Navigate to the [DARE Update Releases](https://github.com/dare-tech/dareupdate-public/releases) page, then under the version marked as **Latest**, click the installer PKG link under **Assets**<br><br><img width="908" alt="image" src="https://user-images.githubusercontent.com/67438911/221536426-5925e07a-a1c8-467f-99e7-47ffb5053bd0.png">

2. In Jamf Pro, navigate to **Settings > Computer Management > Packages** and click **New**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212325710-517bd2f4-3028-42a6-bd5c-4504c1be0a3b.png)<br>
![image](https://user-images.githubusercontent.com/67438911/212325942-d72eacde-3235-4d8a-bbd0-6174813f2c52.png)

3. Set the DARE Update as the category from the **Category** dropdown, then click **Choose File** and select the DARE Update installer PKG you downloaded in the first step, then click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212327750-4f51dace-6906-4e01-9cef-f6cd41d929c8.png)

4. In Jamf Pro, navigate to **Computers > Patch Management**, select the patch title for **DARE Update**, click the **Definition** tab and click **Edit**<br><br>![image](https://user-images.githubusercontent.com/67438911/214837956-7d328b6a-1feb-4037-bce8-426eae434b70.png)

5. Use the **Version** column to locate the version of DARE Update you are patching to (in this example version 5.7.0), then click **Add** under the **Packages** column<br><br>
![image](https://user-images.githubusercontent.com/67438911/214838155-0cbd697d-6461-462e-8a5b-293a43eb0d02.png)

6. Locate the PKG installer for DARE Update you uploaded to Jamf Pro in step 3 (in this example version 5.7.0) and click the **+** button to the left<br><br>
![image](https://user-images.githubusercontent.com/67438911/214839176-6778ccbb-5cb6-46ae-8eb0-f61937ab7d0b.png)

7. Click **Save** to save the package to the definition<br><br>
![image](https://user-images.githubusercontent.com/67438911/214839632-3d18f307-db69-4585-985e-9dabe94748e1.png)

8. Navigate to the **Patch Policies** tab and click **New**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214840491-4e55002d-4191-4cf3-9375-50ffea97cd25.png)

9. In the **General** tab, set an appropriate **Display Name**, ensure the **Enabled** checkbox is checked, ensure the correct **Target Version** is selected and matches up to the version you are deploying, set the distribution method as **Install Automatically** and check the **Patch Unknown Versions** checkbox<br><br>
![image](https://user-images.githubusercontent.com/67438911/214841666-ccd88349-1076-4149-9d5a-a48dd4463dd2.png)

10. In the **Scope** tab, select a desired deployment target for the update and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214842697-ff7a7cee-ac2d-452b-8b30-f717dca6266c.png)

DARE Update will then be patched by the Jamf Pro patch policy at the next check-in. The update is still a silent background install when using this method, meaning users will not be interrupted during the update.

