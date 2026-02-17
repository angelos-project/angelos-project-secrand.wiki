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

Currently Kotlin *1.9.25* is used with Java *17* as a standard setup for now. In `gradle/wrapper/gradle-wrapper.properties` the required Gradle version with download link i found. Consult Kotlin's [compatability guide](https://kotlinlang.org/docs/multiplatform/multiplatform-compatibility-guide.html#version-compatibility) for further information.

## Usage

The sole purpose of **secrand** is to offer an inhouse cryptographically secure pseudo random generator, were the package also offers true random independent of any third party dependency. The purpose is to be independent of any planted weaknesses that many cryptographers suspect exist in various random number generator implementations, whether hardware or software. The only way to be visibly transparent is to offer an open source solution while not depending on anything outside the project, except for System nanosecond and microsecond information. The system clock is clocked on a nanosecond level which is to tight to make any predictable measurements. This Jitter can be used as true random, and tamed into natural random in such a way, that it is impossible to find any patterns except almost undistinguishable entropy.

First of all does **secrand** offer three primitives for easy use: `SecureRandom`, `JitterEntropy`, and `GarbageGarbler` for simple use. Also there are a couple of frameworks built into the packet too.

As of now there are no officially published packages released to any maven repositories yet. This requires a user to download and internally publish the package in order to include it in a project on their own.

1. Clone the [repository](https://github.com/angelos-project/angelos-project-secrand.git) into your favorite IDE, presumably Intellij IDEA.
2. Use the `wrapper` task from the Gradle tab to install the Gradle Wrapper.
3. In a terminal window, first run `./gradlew clean build` and when finished publish by secondly running `./gradlew publishToMavenLocal`.

For security reasons Angelos Project™ never ships binary jars or executables within a Git repo in case they be compromised by a foreign payload of some sort.