## Silent Updates

On an hourly basis, the DARE Update framework compares versions of installed software on client machines to the latest available versions in the cloud. When new updates are available, they are securely downloaded and cached locally, and subsequently the update framework attempts to update the software silently.

Most Apps in our catalog can only be updated safely if they are not running. Providing that the Apps are not running, the update framework will update the software in the background without the user being interrupted. 

If the App is in use, the update will remain cached locally, and the DARE Update framework will continue to attempt to install the update on an hourly basis.


## Scheduled Cached Update Checks

As highlighted above, most Apps in our catalog must be closed whilst updating in order to ensure the update installs safely. This feature supplements the hourly silent update attempts and ensures Apps that are always running are updated regularly. 

Generally speaking, Apps such as web browsers, email clients and conferencing Apps are rarely closed by users. The DARE Update agent is called upon to give your users a nudge towards temporarily quitting the Apps that need to update on a recurring interval. The user experience for this is highly customisable and easy to configure via a JSON schema configuration profile.

On a regular daily interval, the DARE Update agent runs a scheduled cached update check. As part of this check, it reads the **com.dare.update.preferences** configuration profile settings and determines whether to prompt the user based on the configured run limitations. The run limitation option ensures users are only prompted on your desired recurring interval, e.g., once every day, once every week etc. For more information on configuring the preferences configuration profile, see the wiki.

Although the majority of the Apps in our catalog can quit and update within the user session, there are a select few which require a Log Out in order to update. Apps which prompt for a restart, or Apps which are kept running by daemons and cannot be safely updated whilst running are examples of Apps that would cause the user to be prompted to Log Out as opposed to quitting the Apps. 

To see which Apps require a Log Out, navigate to our online [Application Catalog](https://dareupdate.co), and locate the **Logout Required** column.

<img width="628" alt="image" src="https://user-images.githubusercontent.com/67438911/220640629-83869a61-2237-41fb-b9fa-3df8cb1e47cd.png">

## User Experience

* The below prompt is the initial scheduled update prompt shown when deferrals are configured and available<br><br><img width="657" alt="image" src="https://user-images.githubusercontent.com/67438911/220638253-552f8466-33fd-4094-9ca2-8f74490f3a34.png">

* The below prompt is the grace period prompt shown when deferrals are not available<br><br><img width="666" alt="image" src="https://user-images.githubusercontent.com/67438911/220638814-005a7a69-671e-488c-b47d-3b62079c8ead.png">

* The below prompt is shown when the show update progress prompt setting is configured during updates<br><br><img width="566" alt="image" src="https://user-images.githubusercontent.com/67438911/220639099-5eb0befb-39e9-4cda-a3e7-b7adecf36603.png">

* The below prompt is shown when the display complete message setting is configured once all Apps have successfully updated<br><br><img width="564" alt="image" src="https://user-images.githubusercontent.com/67438911/220639459-664836a3-2a25-4ba6-a13b-0e1028b0ee72.png">

### Log Out Updates User Experience

* The below prompt is shown when one or more pending updates require a Log Out to update. In this case, DSS Player requires a restart after any updates are installed, so the user is prompted to log out<br><br><img width="523" alt="image" src="https://user-images.githubusercontent.com/67438911/220656678-1ce16f25-450e-436d-8aab-9f5c5b0a0742.png">

* The below prompt shows the update progress prompt overlayed on the login window after the user selects Log Out on the previous prompt<br><br><img width="1238" alt="image" src="https://user-images.githubusercontent.com/67438911/220658254-d7a252dc-96fc-435c-8b52-f48823685d1b.png">

* In this case DSS Player requires a restart, so the final step of the process is to restart the computer, after which the user can log back in and all Apps are up to date<br><br>
<img width="378" alt="image" src="https://user-images.githubusercontent.com/67438911/220658528-e7e6db26-7abc-4827-9a58-957e32969c91.png"><br><br><img width="658" alt="image" src="https://user-images.githubusercontent.com/67438911/220658638-7ea25ef5-8408-4111-9f9a-2bc6853204b4.png"><br><br><img width="918" alt="image" src="https://user-images.githubusercontent.com/67438911/220658715-4094106a-f29f-472d-9c1a-998cdbfabd48.png">




