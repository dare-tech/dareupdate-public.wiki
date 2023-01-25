## Introduction

When you deploy DARE Update, two launch daemons are created on the client machine. The first daemon is responsible for regularly running the [scheduled cached update check](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) command line option included in the agent, the other is responsible for regularly calling the agent to check for Apps that have been marked for [forced updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates).

When these two command line options are called upon, the agent immediately checks for and applies any configured custom preferences. If no preferences are found, the default preference for each available key is used.

The appearance and behaviour of the update prompts displayed to the user for each feature can be heavily customised to suit your needs and provide the best user experience possible.

The recommended method of deploying these preferences is via the JSON schema configuration profile. This provides an easy to configure graphical user interface which includes full descriptions for each preference key as you configure them. 

_Note: If your MDM does not support JSON schema configuration profiles, you can deploy a custom XML profile using the [included PLIST template](https://github.com/dare-tech/dareupdate-public/blob/main/Configuration%20Profiles/PLIST%20Template/DARE%20Update%20Preferences%20Template.plist) as well as the [Preference Key Reference wiki](https://github.com/dare-tech/dareupdate-public/wiki/Preference-Key-Reference) for guidance. If your MDM does not support custom XML profiles, you can deploy a custom .plist file to `/Library/Preferences/com.dare.update.preferences.plist`._

## Configuring Custom Preferences

* [JSON Schema](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema)<br><br>
* [Preference Key Reference](https://github.com/dare-tech/dareupdate-public/wiki/Preference-Key-Reference)<br><br>
* [Customising Prompt Text](https://github.com/dare-tech/dareupdate-public/wiki/Customising-Prompt-Text)







