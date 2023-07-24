## Introduction

Whenever DARE Update runs, the first thing it checks for is a custom preference profile. Based on these preferences, DARE Update evaluates when to install updates, when to prompt users to quit Apps that need to update, and it applies customisations such as branding, custom text etc. If no preferences are found, the default preference for each available key is used.

The general behaviour of DARE Update as well as the appearance of the update prompts displayed to the user for each update mechanism can be heavily customised to suit your needs and provide the best user experience possible.

The recommended method of deploying these preferences is via the JSON schema configuration profile. This provides an easy to configure graphical user interface which includes full descriptions for each preference key as you configure them. 

_Note: If your MDM does not support JSON schema configuration profiles, you can deploy a custom XML profile using the [included PLIST template](https://github.com/dare-tech/dareupdate-public/blob/main/Configuration%20Profiles/PLIST%20Template/DARE%20Update%20Preferences%20Template.plist) as well as the [Preference Key Reference wiki](https://github.com/dare-tech/dareupdate-public/wiki/Preference-Key-Reference) for guidance. If your MDM does not support custom XML profiles, you can deploy a custom .plist file to `/Library/Preferences/com.dare.update.preferences.plist`._

## Configuring Custom Preferences

* [JSON Schema](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema)<br><br>
* [Preference Key Reference](https://github.com/dare-tech/dareupdate-public/wiki/Preference-Key-Reference)<br><br>
* [Custom Prompt Text Variables](https://github.com/dare-tech/dareupdate-public/wiki/Custom-Prompt-Text-Variable-Reference)


