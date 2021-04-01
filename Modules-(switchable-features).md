These switchable commands are part of **settings.json** ([see](https://github.com/repz-cmod/rzub/blob/6a635acef6176445a331cbc5fdffe7a998f23abf/env/settings-sample.json#L2-L5))

### analytics
For the current version, I encourage everyone to keep this module to `false` in their configuration file. In future releases, there will be a web panel for RZUB that provides analytics data of servers. If you leave the value to `true`, this data will be collected but will never be used.

### access grant
This module allows users to gain certain roles and access to the Discord server by typing a specific message or text input. If you set up the channel ID for the "access grant" feature, it will work automatically and does not require the switch to be on or off. 

### welcome
By having this module enabled, new members will get direct message from your bot. The message data is configurable through **settings.json**

```json
"discord": {
    "welcome": "Welcome message here"
}
```