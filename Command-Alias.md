RZUB let's you enter alias for Discord commands.
You can check the sample of alias configuration in [alias.json](https://github.com/repz-cmod/rzub/blob/main/env/alias-sample.json).

- First rename this file and remove `-sample` from the name.
- Place it under the directory of your "rzub configuration path" or any other directory of your choice
- If you are not using base configuration path, you can pass such argument to your `rzub.jar` in order to set let the bot know about the location of your **alias.json**: `--rzub.conf.alias=/path/to/alias.json`

### Example:

```json
{
  "aliases": {
    "ipb": ["ip-ban", "a"],
    "forum": ["f"]
  }
}
```

Which means you can use `!ip-ban` or even `!a` command in discord and bot will translate it to `!ipb`.

And you can pass `!f` and bot will translate this to `!forum` and returns you the link to forum.