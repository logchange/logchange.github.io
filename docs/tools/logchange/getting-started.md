---
description: Install logchange with Homebrew, Docker, Maven or Gradle, add the first entry and generate CHANGELOG.md.
---

# Getting Started with logchange

At the end of this page you will have a generated `CHANGELOG.md` in your own project. An existing changelog is safe: `init` moves it to `changelog/archive.md`, and its content stays in the generated file.

## Install

=== "CLI"

    With Homebrew on macOS or Linux:

    ```bash
    brew install logchange/tap/logchange
    ```

    Or download the binary for Linux (x64), macOS or Windows from [GitHub Releases](https://github.com/logchange/logchange/releases). It does not need Java.

=== "Docker"

    Nothing to install. Add an alias, and then use the commands from the **CLI** tabs below:

    ```bash
    alias logchange='docker run --rm -it -u "$(id -u):$(id -g)" -v "$PWD:/code" logchange/logchange:1.21.0 logchange'
    ```

    The alias works in Bash and Zsh. With Podman or rootless Docker leave out the `-u` option.

=== "Maven"

    ```xml title="pom.xml"
    <plugin>
        <groupId>dev.logchange</groupId>
        <artifactId>logchange-maven-plugin</artifactId>
        <version>1.21.0</version>
    </plugin>
    ```

    You can also skip `pom.xml` and call the plugin by its full name: `mvn dev.logchange:logchange-maven-plugin:init`.

    The plugin requires Java 17 or newer.

=== "Gradle"

    ```groovy title="build.gradle"
    plugins {
        id 'dev.logchange' version '1.21.0'
    }
    ```

    The plugin requires Java 17 or newer.

## 1. Initialize the project

=== "CLI"

    ```bash
    logchange init
    ```

=== "Maven"

    ```bash
    mvn logchange:init
    ```

=== "Gradle"

    ```bash
    ./gradlew logchangeInit
    ```

You get:

```text
CHANGELOG.md                     generated, do not edit it
changelog/logchange-config.yml   labels and format, optional
changelog/unreleased/            new entries go here
```

## 2. Add the first entry

=== "CLI"

    ```bash
    logchange add
    ```

=== "Maven"

    ```bash
    mvn logchange:add
    ```

=== "Gradle"

    ```bash
    # asks in windows on the desktop, because Gradle has no access to the terminal
    ./gradlew logchangeAdd
    ```

The command asks a few questions and writes the file. You can also create it by hand, only `title` and `type` are required:

```yaml title="changelog/unreleased/oauth-login.yml"
title: Sign in with Google and GitHub
type: added
authors:
  - name: Your Name
    nick: yourhandle
    url: https://github.com/yourhandle
merge_requests:
  - 123
```

Available types: `added`, `changed`, `deprecated`, `removed`, `fixed`, `security`, `dependency_update`, `other`. You can [define your own](reference.md#entry-types).

## 3. Generate the changelog

=== "CLI"

    ```bash
    logchange generate
    ```

=== "Maven"

    ```bash
    mvn logchange:generate
    ```

=== "Gradle"

    ```bash
    ./gradlew logchangeGenerate
    ```

Open `CHANGELOG.md`: your entry is in the `[unreleased]` section. Commit it once now, together with the `changelog` directory. Later, in pull requests, commit only the YAML files, so that `CHANGELOG.md` does not conflict. The release updates it.

## 4. Release a version

=== "CLI"

    ```bash
    logchange release --versionToRelease 1.0.0
    ```

=== "Maven"

    ```bash
    # takes the version from pom.xml, or from -DversionToRelease=1.0.0
    mvn logchange:release
    ```

=== "Gradle"

    ```bash
    # takes the project version, or --versionToRelease 1.0.0
    ./gradlew logchangeRelease
    ```

The entries move to `changelog/v1.0.0/`, `CHANGELOG.md` gets the new section, and `changelog/v1.0.0/version-summary.md` is ready to use as release notes.

## What next

- [Check entries in every pull request](usage.md#cicd-integration), so that a broken file never reaches the release
- [Let CI do the whole release](../../together.md) when you push a `release-*` branch
- [Change labels and format](usage.md#configuration) or [write your own templates](templates.md)
