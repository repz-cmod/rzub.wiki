In order to have full support of all bot features and create discord-iw4madmin mappings, you need to add Javascript plugins under [plugins](https://github.com/repz-cmod/rzub/tree/main/plugins) to your IW4MAdmin Plugins directory.

Make sure to first go through the configurations at top of each plugin. For example, you have to replace the bot URL in those plugin files with a valid IP and port of the running bot server.

Also, if you are making the bot port public, you should make sure you change the token under `security -> token` in both *settings.json* and in plugins.
Try a random string. You can generate one [here](https://passwordsgenerator.net/)