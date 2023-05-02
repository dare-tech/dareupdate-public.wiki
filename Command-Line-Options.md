The DARE Update agent is essentially a macOS command line tool. For the day to day running of DARE Update, launch daemons initiate scheduled and forced updates by utilising the command line options, and likewise Jamf Pro uses the command line options available for features such as Application installs, Self Service updates and marking Apps for forced updates.

The DARE Update agent is located in the `/Library/Application Support/DARE/Bin/` directory, and is symlinked at `/usr/local/bin/dareupdate`.

The command line options available are useful in scenarios such as when testing or troubleshooting DARE Update workflows.

A basic help page can be accessed by typing `dareupdate help` into the command line:

<img width="748" alt="image" src="https://user-images.githubusercontent.com/67438911/235719004-456d8d99-8ac8-4144-a9c7-bb07f00aa322.png">

## Command Line Option Overview

### Silent Application Installs 

**Syntax**: `sudo dareupdate -i "AppIdentifier"`

**Description**: This is the option utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script when performing a silent Application install. When calling this option via command line, replace "AppIdentifier" with the App installation identifier which can be found in our [App catalog](https://dareupdate.co/)

### Application Installs with Installation Progress

**Syntax**: `sudo dareupdate -ip "AppIdentifier"`

**Description**: This is the option utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script when using the `install-showProgress` action to perform an Application install which displays installation progress. When calling this option via command line, replace "AppIdentifier" with the App installation identifier which can be found in our [App catalog](https://dareupdate.co/).

### Force App Updates

**Syntax**: `sudo dareupdate -u force`

**Description**: This is the option called on a recurring basis (by default once every hour) by the forced update daemon located at `/Library/LaunchDaemons/com.dare.update.forcepatch.plist`. This option tells the agent to check for any Apps that have been marked for forced updates. If a forced update receipt is found, the agent will attempt the update. If no receipt is found, the agent will exit and take no further action. To mark an App for a forced update, see the [forced update wiki](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates#marking-apps-for-forced-updates).

### Prompt to Install Cached Updates

**Syntax**: `sudo dareupdate -u prompt`

**Description**: This is the option called on a recurring basis (by default once every 15 minutes) by the scheduled cached update daemon located at `/Library/LaunchDaemons/com.dare.update.notifications.plist`. This option tells the agent to check for any pending cached updates. If the agent finds cached updates, it then checks the configured [run limitation preferences](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema#run-limitations), and if necessary prompts the user to install the pending cached updates. Using this option at the command line will simulate what happens when the daemon calls the option. This is a good way to test the scheduled updates workflow on-demand after configuring your desired [preferences](https://github.com/dare-tech/dareupdate-public/wiki/Customising-Update-Preferences).

### Prompt to Install Cached Updates and Override Limitations

**Syntax**: `sudo dareupdate -u testPrompt`

**Description**: This is identical to the `sudo dareupdate -u prompt` flag, with the exception that all run and elapsed time limitations will be ignored. If you are using the command line options to test DARE Update prompts, this flag is ideal as it can be used to repeatedly display the scheduled update prompts on-demand. 

### On-Demand Cached Update Grace Period Prompt

**Syntax**: `sudo dareupdate -u timerPrompt`

**Description**: When this option is called, the grace period prompt normally shown when all deferrals are used up is displayed. This option was added for customers who prefer not to set a deferral limit for updates and instead wish to set a deadline to install updates, e.g., users are allowed to defer Monday-Thursday, but are then forced to update on Friday. This workflow would consist of the  `/Library/LaunchDaemons/com.dare.update.notifications.plist` daemon calling the `sudo dareupdate -u prompt` option Monday to Thursday, then a second daemon would be present to call the `sudo dareupdate -u timerPrompt` option on a Friday.

### On-demand Jamf Self Service Updates

**Syntax**: `sudo dareupdate -u selfService`

**Description**: This is the option utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script as part of a Jamf Pro policy when a user initiates a Self Service update. The option can be called at any time via the command line and you will get the same result as seen when a user initiates the policy in Jamf Self Service.

### Check for New Updates

**Syntax**: `sudo dareupdate -u check`

**Description**: This option is useful when testing update workflows as it tells DARE Update to check for and download any available App updates. This is the option that is automatically run in the background every hour which either silently installs or caches any available updates. If you are testing scheduled or forced update workflows, ensure that the App you want to be prompted to update is open when you run this, otherwise the App will be silently updated immediately after the update has downloaded and no prompts will be displayed.

### Validate an App Installation Format

**Syntax**: `dareupdate -c "appName"`

**Description**: Outputs whether the defined App installation format is valid. This is not for general use and is utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script when validating if the defined App is valid before proceeding and marking the App for a forced update. For App installation formats, see the online [App Catalog](https://dareupdate.co/).

### Show Help

**Syntax**: `dareupdate help`

**Description**: Displays a basic DARE Update usage page.

### Print Version

**Syntax**: `dareupdate -v` or `dareupdate -version`

**Description**: Displays the version of DARE Update running on the computer.

