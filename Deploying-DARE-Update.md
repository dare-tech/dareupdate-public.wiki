# Introduction

When deploying DARE Update via your MDM, it is important to do so in the order outlined in this wiki. The configuration profiles must be in place prior to pushing out the installer PKG and launch daemon scripts to ensure that DARE Update has the required information by the time it starts to run on your computers.

# Clone the DARE Update repository locally

All of the resources required for these setup steps are included in the Github repository, so before you get started ensure you have cloned the repository locally.

# Create a DARE Update Category

To ensure that all DARE Update configuration is organised and grouped together in your Jamf Pro environment, you first of all need to create a category for DARE Update.

**Creating the DARE Update category**

1. In Jamf Pro, navigate to **Settings > Global > Categories** and click **New**

2. Enter "DARE Update" as the category name and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211056036-96a9d547-93af-44fd-b864-41ee3d392d50.png)

# Configure and upload Configuration Profiles

There are 3 configuration profiles required for DARE Update:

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

## macOS 13 - Pre-Approve DARE Update Login Items<br>


