These switchable featrues are part of **settings.json** ([see](https://github.com/repz-cmod/rzub/blob/6a635acef6176445a331cbc5fdffe7a998f23abf/env/settings-sample.json#L2-L5))

### analytics
For the current version, I encourage everyone to keep this module to `false` in their configuration file. In future releases, there will be a web panel for RZUB that provides analytics data of servers. If you leave the value to `true`, this data will be collected but will never be used.

### access grant
This module **is not** available in modules property. You don't need to set any switch to false to disable this module since it is disabled by default.
 
This module allows users to gain certain roles and access to the Discord server by typing a specific message or text input. If you set up the channel ID for the "access grant" feature, it will start to work automatically. 

### welcome
By having this module enabled, new members will get direct message from your bot. The message data is configurable through **settings.json**

```json
"discord": {
    "welcome": "Welcome message here"
}
```