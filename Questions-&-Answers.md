# Basic Build Issues
A short guide to walk through before filing an issue about build failure.

The first step is to check your build/runtime environment.

1. Check against the `gradle/libs.versions.toml` file that your environment uses the specified:
   * Java version,
   * Kotlin version,
   * Android SDK version.
2. Then check against the `gradle/wrapper/gradle-wrapper.properties` file that your environment has the right Gradle version installed.
3. For [safety reasons](https://github.com/gradle/gradle/issues/25784) the project repositories do not ship the `gradle-wrapper.jar`, instead Use `curl` or `wget` to download it from, or from within Intellij IDEA use the *Tasks -> build setup -> wrapper* [task](https://www.jetbrains.com/help/idea/work-with-gradle-tasks.html#gradle_tasks) to install it properly for you 