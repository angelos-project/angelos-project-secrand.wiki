# Basic Build Issues
A short guide to walk through before filing an issue about build failure.

The first step is to check your build/runtime environment.

1. Check against the `gradle/libs.versions.toml` file that your environment uses the specified:
   * Java version,
   * Kotlin version,
   * Android SDK version.
2. Then check against the `gradle/wrapper/gradle-wrapper.properties` file that your environment has the right Gradle version installed.
3. If the `gradle-wrapper.jar` is missing it isn't included in the repositories for [safety reasons](https://github.com/gradle/gradle/issues/25784), for the risk of malware infection. Instead do the following of two:
   * (on you own risk) run `curl -L --fail --show-error -o gradle/wrapper/gradle-wrapper.jar https://raw.githubusercontent.com/gradle/gradle/v<X.Y.Z>/gradle/wrapper/gradle-wrapper.jar`
   * or, from within Intellij IDEA use the *Tasks -> build setup -> wrapper* [task](https://www.jetbrains.com/help/idea/work-with-gradle-tasks.html#gradle_tasks) to install it properly for you.

## ANDROID_HOME is missing

If your ANDROID_HOME is missing it is most likely because you just cloned the repository.

1. Create a file in the downloaded project called `local.properties`. **Note**: do not add to Git.
2. Then add the variable for android path:
   1. macOS -> `sdk.dir=/Users/<usrename>/Library/Android/sdk`
