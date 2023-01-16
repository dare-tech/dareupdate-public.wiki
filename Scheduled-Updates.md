## Silent Updates

On an hourly basis, the DARE Update framework compares versions of installed software on client machines to the latest available versions in the cloud. When new updates are available, they are securely downloaded and cached locally, and subsequently the update framework attempts to update the software silently.

Most Apps in our catalog can only be updated safely if they are not running. Providing that the Apps are not running, the update framework will update the software in the background without the user being interrupted. 

If the App is in use, the update will remain cached locally, and the DARE Update framework will continue to attempt to install the update on an hourly basis.


## Scheduled Cached Update Checks

As highlighted above, most Apps in our catalog must be closed whilst updating in order to ensure the update installs safely. This feature supplements the hourly silent update attempts and ensures Apps that are always running are updated regularly. 

Generally speaking, Apps such as web browsers, email clients and conferencing Apps are rarely closed by users. The DARE Update agent is called upon to give your users a nudge towards temporarily quitting the Apps that need to update on a recurring interval. The user experience for this is highly customisable and easy to configure via a JSON schema configuration profile.

On a regular daily interval, the DARE Update agent runs a scheduled cached update check. As part of this check, it reads the **com.dare.update.preferences** configuration profile settings and determines whether to prompt the user based on the configured run limitations. The run limitation option ensures users are only prompted on your desired recurring interval, e.g., once every day, once every week etc. For more information of configuring the preferences configuration profile, see the wiki.

Although the majority of the Apps in our catalog can quit and update within the user session, there are a select few which require a Log Out in order to update. Apps which prompt for a restart, or Apps which are kept running by daemons and cannot be safely updated whilst running are examples of Apps that would cause the user to be prompted to Log Out as opposed to quitting the Apps. 

To see which Apps require a Log Out, navigate to our online [Application Catalog](https://dare.tech/applications/), and locate the **Logout Required** column.

![image](https://user-images.githubusercontent.com/67438911/212689758-163363dc-4c5a-49ad-935a-0dfac5955930.png)


### User Experience

The below user experience video demonstrates a typical user prompt displayed to the user when there are a number of Apps that need to quit to update.

[![Click for User Experience](https://user-images.githubusercontent.com/67438911/212687768-4f1d65f3-206c-4343-883b-396a1dc2cbe9.png)](https://user-images.githubusercontent.com/67438911/212686122-12fd4a09-a58f-4662-8ce5-5c5a8d19e0ff.mp4)
