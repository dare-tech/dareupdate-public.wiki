If you choose to customise the text on any of the update prompts, you can use variables to include important information such as deferrals remaining, configured grace periods etc as part of your custom message.

Use the below reference guide when configuring custom update prompt messages.

| Variable Name      | Description |
| -----------        | ----------- |
| \*\*Example Text\*\*  | Displays text in bold        |
| \n\n  | Adds a line break       |
| updateButton      | Displays the update button label       |
| logOutButton  | Displays the Log Out button label        |
| deferButton  | Displays the Defer button label        |
| deferCount  | Displays the number of remaining deferrals the user is allowed        |
| updateCount  | Displays the number of pending App updates       |
| appName  | When only one App has a pending update, this variable displays the name of the App which has the pending update     |
| appList  | Displays a comma separated list of Apps when more than one App has a pending update       |
| gracePeriod  | Displays the configured grace period. Note: there is no requirement to specify minutes/hours after the variable as this is already included as part of the variable      |

Example custom message:

    appName **needs to quit** before it can be updated\n\nPlease save your work and click **updateButton**\n\nAlternatively, click **deferButton** to defer the update until later\n\nYou have deferCount remaining deferrals

Result:

<img width="549" alt="image" src="https://user-images.githubusercontent.com/67438911/203436080-b3753764-a67b-48d3-83f8-f58d9ef66c2e.png">
