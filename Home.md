Welcome to the angelos-project-secrand wiki!

## Project File Structure

Every project in the Organization should have the same elementary layout. It is a Gradle multi-project Kotlin/Multiplatform project setup.
Technically it is only one subproject that is the real project to be published, the other subprojects are auxiliary to the main one.

All subprojects are declared in the `settings.gradle.kts` file in the project root directory.

* **`:library`**, is the main library that is to be published under the whole projects name, all necessary code and a basic test-suite is placed here. It follows the best layout possible for an organized Kotlin/Common project. Seldom are other build targets used except `commonMain`.

* **`:jazzer`**, is a possible side auxiliary with the purpose to accommodate a setup for fuzzing. It uses a standard Java based library. Because it's not yet standard Kotlin fuzzing, the fuzzing tests are kept in a `jvmMain` build target. 

* **`:benchmark`**, is an alternative side auxiliary for performing diverse benchmark tests on some functionality from the main library. Most code is hosted either in `commonMain` or `jvmMain` build targets.

## Versioning

Setting the version number for the whole project at a repository level is done in `gradle/libs.versions.toml`. TOML is a format for importing
values into hash-tables which then can be accessed within project configuration files in Kotlin DSL format.
It is important to use the prescribed Java version, which is a major LTS version. In the same file all the libraries and plugins should be enumerated and used. 

Currently Kotlin *1.9.25* is used with Java *17* as a standard setup for now. In `gradle/wrapper/gradle-wrapper.properties` the required Gradle version with download link i found. Consult Kotlin's [Kotlin's compatability](https://kotlinlang.org/docs/multiplatform/multiplatform-compatibility-guide.html#version-compatibility) for further information.

