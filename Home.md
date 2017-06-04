# Basic instructions
## How to build the project:
* Run `gradle build install` in a terminal. This will add the plugin to your local maven repo and allow it to be used in any project on your computer.

## How to add the plugin to a project:
* Create a new Android project.
* In the root build.gradle add `mavenLocal()` to the repositories element and add `classpath 'net.leejjon.gradle:leejjon-gradle-plugin:1.0.0-SNAPSHOT'`
* In the build.gradle of the app module add `apply plugin: 'net.leejjon.gradle.plugin'` to the top (under `apply plugin: 'com.android.application'`).
* Under the apply plugin definitions, add:
```groovy
leejjonSetting {
    message = "Hi from an extension"
}
```

## Run the project:
* Run `gradle app:leejjonTask` in a terminal where 'app' is de default name of the submodule in an android project and leejjonTask is the name I specified for my task.

## Debug the plugin
* In IntelliJ open the project that uses the plugin (use the gradle import wizard). 
* Go to "Run/Debug Configurations" and create a new Gradle configuration.
* Give it a name like 'debug server leejjon plugin', select the project location and enter `leejjonTask` in tasks.
* In VM options, add: `-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005`
* Save the configuration and run the it. It will not actually start, but wait for a debugger to connect.
* Open the leejjon-gradle-plugin in IntelliJ (also use the gradle import wizard). 
* Go to "Run/Debug Configurations" and add a new Remote configuration.
* Give it a name like 'debug client leejjon plugin' and select the leejjon-gradle-plugin project in the checkbox `Search sources using module's classpath:`.
* Now when you have selected this remote configuration put a breakpoint in the greet() method of the LeejjonTask class  and click on the debug button. The configuration in the other IntelliJ instance will start running until it hits your breakpoint.
