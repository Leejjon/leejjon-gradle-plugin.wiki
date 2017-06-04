# How to build the project:
* Run `gradle build install`. This will add the plugin to your local maven repo and allow it to be used in any project on your computer.

# How to add the plugin to a project:
* Create a new Android project.
* In the root build.gradle add `mavenLocal()` to the repositories element and add `classpath 'net.leejjon.gradle:leejjon-gradle-plugin:1.0.0-SNAPSHOT'`
* In the build.gradle of the app module add `apply plugin: 'net.leejjon.gradle.plugin'` to the top (under `apply plugin: 'com.android.application'`).
* Under the apply plugin definitions, add:
```groovy
leejjonSetting {
    message = "Hi from an extension"
}
```