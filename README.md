# FRC Team 948 - NRG Common Java Library

[![Javadoc](https://img.shields.io/badge/JavaDoc-Online-green)](https://NRG948.github.io/nrgcommon/javadoc/nrgcommon/javadoc)

## Overview

This repository contains common code that is shared among robots created by [FRC Team 948 - Newport Robotics Group (NRG)](https://www.nrg948.com/).

The NRG Common Java Library is made up of several subprojects each publishing their own module to Github Packages. Add each module as needed to the `dependencies` section in your robot's `build.gradle` file.

The following table lists the current subprojects.

| Subproject | Description |
|------------|-------------|
| `nrgcommon`  | Common definitions and utilities used by all subprojects and robot code. |
| `nrgcommon-ctre` | Motor controller and sensor implementations based on the [CTR Electronics Phoenix 6 library](https://docs.ctr-electronics.com/). |
| `nrgcommon-processor` | Annotation processor for the autonomous and dashboard annotations defined by `nrgcommon`. |
| `nrgcommon-rev` | Motor controller and sensor implementations based on the [REVLib library](https://docs.revrobotics.com/revlib). |
| `nrgcommon-swerve` | NRG948 Swerve drive implementation. |

## Releases

The table below lists the published versions of the library and the WPILib release version required to use it.

| Version           | Git Tag/Branch | Required WPILib Version |
|-------------------|----------------|-------------------------|
| 2026.3.1-SNAPSHOT | main           | 2026.2.1                |
| 2026.2.4          | v2026.2.4      | 2026.2.1                |
| 2025.3.2          | v2025.3.2      | 2025.3.2                |
| 2025.1.0          | v2025.1.0      | 2025.1.1                |
| 2024.3.1          | v2024.3.1      | 2024.3.1                |
| 2023.4.0          | v2023.4.0      | 2023.4.2                |
| 2023.2.0          | v2023.2.0      | 2023.2.1                |
| 2022.1.0          | v2022.1.0      | 2022.4.1                |

## How to use the library in a Robot project

The library is published to GitHub Packages. Because GitHub Packages requires authentication even for installing packages, you will need to first [create a personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token). The token only needs the `packages:read` scope.

Once you have created the token, add the following entries to `$HOME/.gradle/gradle.properties` replacing `USERNAME` with your GitHub user name and `TOKEN` with the token value itself.

```properties
gpr.user=USERNAME
gpr.key=TOKEN
```

Next, add the NRG Common package repository to your `build.gradle` file. Use of the Elvis operator (`?:`) to get the GitHub Actor and Token is optional but enables the library to be consumed when the code is built during a GitHub Action.

```gradle
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/NRG948/nrgcommon")
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("gpr.key") ?: System.getenv("GITHUB_TOKEN")
        }
    }
}
```

Finally, add the `nrgcommon` module and its annotation processor as dependencies in your `build.gradle` file.

```gradle
def nrgcommon = [
    version: 2026.2.4
]

dependencies {
    annotationProcessor "com.nrg948:nrgcommon-processor:${nrgcommon.version}"

    implementation "com.nrg948:nrgcommon:${nrgcommon.version}"
    // Add other `nrgcommon-*` modules as needed
}
```

> **NOTE:** If you want the latest build from `main`, use version `'2026.3.1-SNAPSHOT'`. There may be breaking changes and it certainly will not be as stable, so use with caution.

On the next build, the library will be downloaded from GitHub packages and installed in the Gradle build cache.

## How to build the library

The NRG Common library is made up of several subprojects. To reduce duplication and ease dependency management, common build settings are defined in a [Convention Plugin](https://docs.gradle.org/current/userguide/implementing_gradle_plugins_convention.html) under the `buildSrc/` directory. Dependent library versions are defined in the [Version Catalog]() in the `gradle/libs.version.toml` file. Common properties are defined in the `gradle.properties` file at the root of this repository.

To build the NRG Common library, run the following command from the root directory of the repository at a command prompt:

* On Windows

    ```pwsh
    ./gradlew build -Dorg.gradle.java.home="C:\Users\Public\wpilib\2026\jdk"
    ```

* On Linux and Mac OS

    ```sh
    ./gradlew build -Dorg.gradle.java.home="~/wpilib/2026/jdk"
    ```

When testing changes to the NRG Common library, build and publish the library to the local Maven repository.

* On Windows

    ```pwsh
    ./gradlew build publishToMavenLocal -Dorg.gradle.java.home="C:\Users\Public\wpilib\2026\jdk"
    ```

* On Linux and Mac OS

    ```sh
    ./gradlew build publishToMavenLocal -Dorg.gradle.java.home="~/wpilib/2026/jdk"
    ```

The library can then be included in your robot project from the local Maven repository by including it and a dependency on the latest snapshot version in your `build.gradle` file:

```gradle
repositories {
    mavenLocal()
}

def nrgcommon = [
    version: 2026.3.1-SNAPSHOT
]

dependencies {
    annotationProcessor "com.nrg948:nrgcommon-processor:${nrgcommon.version}"

    implementation "com.nrg948:nrgcommon:${nrgcommon.version}"
    // Add other `nrgcommon-*` modules as needed.
}
```

