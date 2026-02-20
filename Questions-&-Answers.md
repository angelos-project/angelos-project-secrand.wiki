# Basic Build Issues
A short guide to walk through before filing an issue about build failure.

The first step is to check your build/development environment.

1. Check against the `gradle/libs.versions.toml` file that your environment uses the specified:
   * Java version,
   * Kotlin version,
   * Android SDK version.
2. Then check against the `gradle/wrapper/gradle-wrapper.properties` file that your environment has the right Gradle version installed.
3. For safety reasons the project repositories do not ship the `gradle-wrapper.jar` to mitigate the risk of malware infection.