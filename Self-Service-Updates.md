Pending App updates can also be installed on-demand by the user via Jamf Self Service integration. It is important to encourage your users to utilise this feature whenever they have the opportunity, as it could prevent them being prompted to install updates when it is less convenient to do so.

The default [Scheduled Update](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) prompts inform the user of this feature when the user has deferrals remaining.

![image](https://user-images.githubusercontent.com/67438911/212737057-ddb26b5f-4e55-441d-afb6-529ed663690d.png)

The Self Service feature is a command line option included in the DARE Update agent. The **DARE Update - Install or Update** script is used to create the Self Service policy. For full instructions on creating the Self Service policy, see the [deployment wiki](https://github.com/dare-tech/dareupdate-public/wiki/Self-Service-Policy).

## User Experience

* By default, the Application Updates policy can be found in the Application Updates category<br><br><img width="964" alt="image" src="https://user-images.githubusercontent.com/67438911/220915994-b9b66ca6-7406-4deb-887a-405410f72b0c.png">

* After running the policy, the below prompt is briefly displayed whilst the update framework checks for any required App updates<br><br><img width="965" alt="image" src="https://user-images.githubusercontent.com/67438911/220916568-e9f8b6be-089a-489e-995e-60dc28e7e6e1.png">

* If an update is required, users see a prompt like the below. If the user skips the update at this point, any remaining scheduled update deferrals are unaffected<br><br><img width="702" alt="image" src="https://user-images.githubusercontent.com/67438911/220914646-5d947b74-6992-423d-8fb5-f1c69978ec9c.png">

* If update the update progress prompt is enabled within the scheduled update settings, the user will see the below prompt during the update<br><br><img width="968" alt="image" src="https://user-images.githubusercontent.com/67438911/220915460-35783fab-a106-4d58-8587-1bb175d9219a.png">

* If a user initiates the policy when there are no pending updates, they will see the below prompt<br><br>



