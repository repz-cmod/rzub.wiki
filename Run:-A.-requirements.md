List of what you need in order to run and possibly even build RZUB:

- Java 8+ installed on your system
- Apache maven **(only if you want to build from scratch)**

You can find our JAR releases (in `rzub.zip` files) in [releases](https://github.com/repz-cmod/rzub/releases) section. That should be enough for you if you don't want to make changes to the source code.

To build from scratch (Apache maven required), clone the repository, make your changes and run this command in project root:

```
maven clean package -DskipTests
```
You now have `rzub.jar` in the `target` folder.
