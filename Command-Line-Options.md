The DARE Update agent is essentially a macOS command line tool. For the day to day running of DARE Update, the recurring run launch daemon initiates background, scheduled and forced updates by utilising the command line options. Likewise, the [Install or Update script](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) which integrates with MDMs such as Jamf Pro and Microsoft Endpoint Manager utilises the command line options for features such as Application installs, Jamf Pro Self Service updates and marking Apps for forced updates.

The DARE Update agent is located in the `/Library/Application Support/DARE/Bin/` directory, and is symlinked at `/usr/local/bin/dareupdate`.

The command line options available are useful in scenarios such as when testing or troubleshooting DARE Update workflows.

A basic help page can be accessed by typing `dareupdate help` into the command line:

<img width="742" alt="image" src="https://github.com/admccarty/DARE-Update/assets/40456742/ac5f36f8-8dff-4070-ac0f-ebcfa1eb58a7">

## Command Line Option Overview

### Silent Application Installs 

**Syntax**: `sudo dareupdate -i "AppIdentifier"`

**Description**: This is the option utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script when performing a silent Application install. When calling this option via command line, replace "AppIdentifier" with the App's Unique Identifier which can be found in our [App catalog](https://dare.tech/zappl/#appcatalog)

### Application Installs with Installation Progress

**Syntax**: `sudo dareupdate -ip "AppIdentifier"`

**Description**: This is the option utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script when using the `install-showProgress` action to perform an Application install which displays installation progress. When calling this option via command line, replace "AppIdentifier" with the App's Unique Identifier which can be found in our [App catalog](https://dare.tech/zappl/#appcatalog).

### Recurring Run Mechanism

**Syntax**: `sudo dareupdate -u run`

**Description**: **Not for general use**. This option is called upon once every 15 minutes by the recurring run daemon located at `/Library/LaunchDaemons/com.dare.update.run.plist` and is responsible for checking for forced update receipts, checking for new updates on an hourly basis and running the scheduled update mechanism in line with any configured custom preferences.

### Force App Updates

**Syntax**: `sudo dareupdate -u force`

**Description**: This option can be called manually to tell the agent to check for any Apps that have been marked for forced updates. If a forced update receipt is found, the agent will attempt the update. If no receipt is found, the agent will exit and take no further action. To mark an App for a forced update, see the [forced update wiki](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates#marking-apps-for-forced-updates). This option is also called automatically every 15 minutes as part of the run flag by the main recurring run daemon located at `/Library/LaunchDaemons/com.dare.update.run.plist`. 

### Prompt to Install Cached Updates

**Syntax**: `sudo dareupdate -u prompt`

**Description**: This option can be called manually to tell the agent to check for any pending cached updates. If the agent finds cached updates, it then checks the configured [run limitation preferences](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema#run-limitations), and if necessary prompts the user to install the pending cached updates. Using this option at the command line will simulate what happens when the daemon calls the option. This is a good way to test the scheduled updates workflow on-demand after configuring your desired [preferences](https://github.com/dare-tech/dareupdate-public/wiki/Customising-Update-Preferences). This option is also called automatically every 15 minutes as part of the run flag by the main recurring run daemon located at `/Library/LaunchDaemons/com.dare.update.run.plist`. 

### Prompt to Install Cached Updates and Override Limitations

**Syntax**: `sudo dareupdate -u testPrompt`

**Description**: This is identical to the `sudo dareupdate -u prompt` flag, with the exception that all run and elapsed time limitations will be ignored. If you are using the command line options to test DARE Update prompts, this flag is ideal as it can be used to repeatedly display the scheduled update prompts on-demand. 

### On-Demand Cached Update Grace Period Prompt

**Syntax**: `sudo dareupdate -u timerPrompt`

**Description**: When this option is called, the grace period prompt normally shown when all deferrals have been used is displayed. This option is mainly used during testing, or when creating custom bespoke workflows for forcing updates on set deadlines as opposed to the recurring automation that DARE Update natively offers.

### On-demand Jamf Self Service Updates

**Syntax**: `sudo dareupdate -u selfService`

**Description**: This is the option utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script as part of a Jamf Pro policy when a user initiates a Self Service update. The option can be called at any time via the command line and you will get the same result as seen when a user initiates the policy in Jamf Self Service.

### Check for New Updates

**Syntax**: `sudo dareupdate -u check`

**Description**: This option is useful when testing update workflows as it tells DARE Update to check for and download any available App updates. This option is automatically run in the background once every hour, and is responsible for silently installing updates for Apps that are not running and caching updates for Apps that are running. If you are testing scheduled or forced update workflows, ensure that the App you want to be prompted to update is open when you run this, otherwise the App will be silently updated immediately after the update has downloaded and no prompts will be displayed.

### Validate an App Installation Format

**Syntax**: `dareupdate -c "appName"`

**Description**: Outputs whether the defined App installation format is valid. This is not for general use and is utilised by the [DARE Update - Install or Update](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh) script when validating if the defined App is valid before proceeding and marking the App for a forced update. For App installation formats, see the online [App Catalog](https://dare.tech/zappl/#appcatalog).

### Show Help

**Syntax**: `dareupdate help`

**Description**: Displays a basic DARE Update usage page.

### Print Version

**Syntax**: `dareupdate -v` or `dareupdate -version`

**Description**: Displays the version of DARE Update running on the computer.

