The final step of the deployment is optional, but is recommended if you wish to utilise the Patch Management overview in Jamf Pro to track versions of Applications that do not have patch titles available natively in Jamf Pro.

There are a select few Applications in our App catalog that do not have patch titles natively available in Jamf Pro, but you can add in the DARE Update patch source to keep track of those titles. To see which Apps require the DARE Update patch source for version tracking, refer to the **Patch Title** column in the [App catalog](https://dare.tech/zappl/#appcatalog). Apps marked as **Jamf** have titles natively available in Jamf, items marked as **DARE** require the DARE Update patch source for version tracking.

The DARE Update patch source is also useful for tracking which versions of DARE Update are running across your estate.

### Adding the DARE Update Patch Source

1. In Jamf Pro, navigate to **Settings > Computer Management > Patch Management**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214828114-e51b60e3-f16a-45fb-a249-eff96a594611.png)

2. Next to **Patch External Source**, click **New**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214828572-6fe86764-88cc-4388-a0d9-5dc36a04c7ac.png)

3. Set the Display Name as **DARE Update**, ensure the **Enabled** checkbox is checked, set the Server as **3652e4wp.appcatalog.jamfcloud.com**, the Port as **443**, ensure the **Use SSL** checkbox is checked and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/214829354-afad1b0d-43d0-4bef-a897-d428bd25c12d.png)

You will then be able to add all App titles available in the DARE Update patch title source in Jamf Pro by navigating to **Computers > Patch Management > New** then select the desired App from the DARE Update list.

![image](https://user-images.githubusercontent.com/67438911/214835535-f9c29c92-315b-40bc-a4a0-25b52e7a0f39.png)

