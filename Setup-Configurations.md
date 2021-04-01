There are two configuration files that you will need to run RZUB. These configuration files are available in [env directory](https://github.com/repz-cmod/rzub/tree/main/env).

Rename them to `settings.json` and `access.json` by editing their filenames to remove `-sample`.

You may want to keep these files in the same directory as `rzub.jar` or learn how to pass their location to the JAR file in the **Run** section below.

#### settings.json

Base configuration of the bot

- In modules section, you can enable or disable application modules by changing values to `true` or `false`. See [modules-section](#modules-switchable-features) below.
- `iw4madminUrl` should point to your IW4MAdmin URL ending with a `/`
- You need to create a database for this bot.
  - The fastest way to initialize database for the bot is to set `"hbm2ddl": "create"` in settings.json for the first run. This initializes the database for you.
  - Then, for normal runs change it to `"hbm2ddl": "validate"`. (restart is required)
  - If you are updating the bot and you need the database to be updated, it is probably best to set  `"hbm2ddl": "update"`
  - Supported `driver` values:
    - `org.mariadb.jdbc.Driver` (MariaDB, default)
    - `com.mysql.jdbc.Driver` (MySQL)
  - Supported `dialect` values:
    - `org.hibernate.dialect.MariaDB103Dialect` (MariaDB, default)
    - `org.hibernate.dialect.MySQL5InnoDBDialect` (MySQL InnoDB)
- `discord -> token`: bot token on discord
- `discord -> channels -> access-grant`: ID of the channel used for "access grant" feature (see modules; this can be disabled, empty value will also work)
- `security -> token`: setup a token here to be used in plugins in order to keep the bot safe from being abused by invalid IP-Range bans and tracking information
- `switches -> ipb-client-date-sensitive`: if enabled, IP-Range and IP-Region bans will ensure the client to be banned has more than 7 hours of playtime


#### access.json

Using this configuration file you can determine which users or roles can access certain commands using a list of their IDs. You can also go crazy and make them public, which is not recommended!