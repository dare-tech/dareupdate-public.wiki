## Preference Key Reference

The below plist key reference is to be used for guidance when configuring custom DARE Update preferences when your MDM does not support JSON schema configuration profiles. If you are using Jamf Pro, use the [JSON Schema guide](https://github.com/dare-tech/dareupdate-public/wiki/Configuring-JSON-Schema) instead.

The plist structure consists of two main preference dictionaries; the [Scheduled Updates](https://github.com/dare-tech/dareupdate-public/wiki/Scheduled-Updates) preferences and the [Forced Updates](https://github.com/dare-tech/dareupdate-public/wiki/Forced-Updates) preferences.

## Scheduled Updates

**ScheduledUpdates** is the key label for the Scheduled Updates preference dictionary. The below keys are available to configure in this dictionary.

### Run Limitations



| Key | Description | Example|
| ----------- | ----------- | ----------- |
| xmlKeyHere | This is an example of a description of what the key does. This key is used to configure etc etc This is an example of a description of what the key does. This key is used to configure etc etcThis is an example of a description of what the key does. This key is used to configure etc etc | \<key\>exampleKey\</key\><br>\<string\>exampleString\</string\> |