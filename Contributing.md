## Theme source files

The source files for this theme are stored in the `scripts/config` directory. They are built into the theme files by running `python scripts/build.py`. Python 3 and PyYAML are required.

## Building the plugin

To build the plugin, run `./gradlew build`. If using IntelliJ, sync the Gradle project and run the **Build** task.

## Testing the plugin

To test the plugin, run `./gradlew runIde` to build and launch the plugin in a fresh instance of IntelliJ. If using IntelliJ, run the **Run IDE** task. All plugins will be disabled and settings will be the default settings for a new installation. When first running this task, you will need to change the appearance to Darcula to enable the one dark themes in the color schemes. Select whichever scheme you wish to test, and save the settings.

Note that if you are prompted to restart when using the test IDE, you will need to restart the Gradle task after restarting the IDE because the plugins and settings will only be disabled for the first time the program is executed.