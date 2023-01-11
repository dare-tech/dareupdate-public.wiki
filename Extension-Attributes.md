If Jamf Pro is your MDM, you can utilise the included extension attributes for better visibility over the status of DARE Update across your estate.

For more information on Jamf Pro extension attributes, [click here](https://docs.jamf.com/10.42.0/jamf-pro/documentation/Computer_Extension_Attributes.html?hl=attributes).

# Uploading Extension Attributes

1. In Jamf Pro, navigate to **Settings > Computer Management > Extension Attributes**<br><br><img width="666" alt="image" src="https://user-images.githubusercontent.com/67438911/211407343-8912166e-4604-459b-8190-d4c89a85eeb7.png">

2. Click **Upload**<br><br><img width="596" alt="image" src="https://user-images.githubusercontent.com/67438911/211407724-56cd260c-330f-472a-8af6-a6befc1bb70d.png">

3. Click **Choose File**, then in your downloaded Github repository resources, navigate to the **Extension Attributes** directory and select an extension attribute to upload, and click **Upload**<br><br><img width="493" alt="image" src="https://user-images.githubusercontent.com/67438911/211407078-a368e114-fa32-43e1-ba1c-05a787916c0c.png">

4. Select your desired inventory display category (Extension Attributes category is recommended) and click **Save**<br><br><img width="525" alt="image" src="https://user-images.githubusercontent.com/67438911/211406842-6dca998e-7bff-46b5-be77-a9fb752d5239.png">

Repeat the above steps for all the included extension attributes.

# Extension Attribute Overview

## DARE Update - Cached Updates

This extension attribute displays a list containing any pending cached updates. Updates are cached locally when the update framework is unable to silently update the App due to it being in use. The user will be prompted to quit the App(s) in this list the next time the DARE Update agent runs a scheduled cached update check.

<img width="546" alt="image" src="https://user-images.githubusercontent.com/67438911/211402192-b86a355a-be24-4186-b874-598c38d0117c.png">
<br>
<img width="390" alt="image" src="https://user-images.githubusercontent.com/67438911/211402419-a3641610-1b70-4bb3-9876-b6781c09f2f9.png">

## DARE Update - Deferrals Remaining

If you have deferrals configured for scheduled updates in the DARE Update agent preferences, the amount of allowed remaining deferrals is displayed here.

<img width="268" alt="image" src="https://user-images.githubusercontent.com/67438911/211403462-246640d0-d280-4bf3-9d96-b60c3870c24d.png">

## DARE Update - Installation Status

Use this extension attribute to determine whether DARE Update is installed.

<img width="302" alt="image" src="https://user-images.githubusercontent.com/67438911/211404019-e01409e5-3cab-4d26-a050-2729e740ac19.png">

## DARE Update - Last Patch Day Status

If you have configured the Patch Day run limitation option in the DARE Update agent preferences, this extension attribute shows whether or not the computer was online on the last patch day.

"Online" or "Offline" are the expected results. This is not applicable when using the run frequency limitation option.

<img width="304" alt="image" src="https://user-images.githubusercontent.com/67438911/211404839-fec8c350-61ae-4fcd-ab8d-bf55b66d4e41.png">

## DARE Update - Last Run Result

Use this to view the result of the last scheduled or forced update. The following information may be displayed in this extension attribute:

* Whether updates were required
* Whether the user updated or deferred
* Whether the update completed or failed
* Error information

All output includes timestamps and logged in user information.

<img width="663" alt="image" src="https://user-images.githubusercontent.com/67438911/211427675-7a5c151a-6a09-4c86-ad6f-c55fe656f95a.png"><br>
<img width="656" alt="image" src="https://user-images.githubusercontent.com/67438911/211427915-814ee638-f746-4e66-b358-23f92cffd618.png"><br>
<img width="622" alt="image" src="https://user-images.githubusercontent.com/67438911/211428099-250dd2e6-319f-48b5-943e-8d165676691e.png"><br>
<img width="657" alt="image" src="https://user-images.githubusercontent.com/67438911/211428392-d679bbde-7ba1-4837-82a5-f2e6429dd8a8.png">


***

Next step: [Upload Jamf Pro Scripts](https://github.com/dare-tech/dareupdate-public/wiki/Scripts)





