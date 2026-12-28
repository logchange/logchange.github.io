---
description: All commands and options of logchange for CLI, Maven and Gradle, the YAML entry format and the configuration file.
---

# logchange Reference

## CLI Commands

### Common Options

These options work with every command. In `archive` `--version` has a different meaning, and there is no `--help`.

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--path` | `-p` | `.` | Project root directory path |
| `--verbose` | `-v` | | Show debug messages |
| `--help` | `-h` | | Show help information |
| `--version` | `-V` | | Show version information |

### logchange init

Initialize a project with a logchange structure.

```bash
logchange init [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--path, -p` | current directory | Directory to initialize |
| `--inputDir` | `changelog` | Input directory name |
| `--unreleasedVersionDir` | `unreleased` | Unreleased changes directory |
| `--outputFile` | `CHANGELOG.md` | Output changelog filename |

**Examples:**
```bash
# Initialize current directory
logchange init

# Initialize specific directory
logchange init --path /path/to/project

# Custom directory structure
logchange init --inputDir changes --outputFile CHANGES.md
```

### logchange add

Create a new changelog entry.

```bash
logchange add [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--path, -p` | current directory | Project root directory |
| `--inputDir` | `changelog` | Input directory |
| `--unreleasedVersionDir` | `unreleased` | Directory for new entries |
| `--fileName` | asked | Entry filename, required with `--batchMode` and `--empty` |
| `--batchMode` | `false` | Non-interactive mode |
| `--empty` | `false` | Create empty entry template |
| `--skipIfFileAlreadyExists` | `false` | Finish without an error when the file already exists |
| `--title` | | Entry title |
| `--author` | | Author info (format: "name; nick; url") |
| `--authors` | | Multiple authors (comma-separated) |
| `--type` | | Change type |
| `--link.name` | | Link name |
| `--link.url` | | Link URL |

**Examples:**
```bash
# Interactive entry creation
logchange add

# Batch mode with predefined values
logchange add --batchMode --fileName user-auth.yml --title "Add user authentication" --type added

# Empty template
logchange add --empty --fileName new-feature.yml

# Multiple authors
logchange add --batchMode --fileName team-work.yml --title "Our change" --type added --authors "John Doe; johndoe; https://github.com/johndoe, Jane Smith; jsmith; https://github.com/jsmith"
```

### logchange example

Generate a pre-filled example entry.

```bash
logchange example [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--path, -p` | current directory | Project root directory |
| `--inputDir` | `changelog` | Input directory |
| `--unreleasedVersionDir` | `unreleased` | Directory for example |
| `--fileName` | `00000-entry.yml` | Example filename |

### logchange generate

Generate CHANGELOG.md from entries.

```bash
logchange generate [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--path, -p` | current directory | Project root directory |
| `--inputDir` | `changelog` | Input directory |
| `--outputFile` | `CHANGELOG.md` | Output filename |
| `--configFile` | `logchange-config.yml` | Configuration file |

### logchange lint

Validate YAML entries and configuration.

```bash
logchange lint [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--path, -p` | current directory | Project root directory |
| `--inputDir` | `changelog` | Input directory |
| `--outputFile` | `CHANGELOG.md` | Output filename (for validation) |
| `--configFile` | `logchange-config.yml` | Configuration file |

### logchange release

Create a release by moving unreleased entries.

```bash
logchange release [options]
```

| Option                   | Default                | Description                                       |
|--------------------------|------------------------|---------------------------------------------------|
| `--path, -p`             | current directory      | Project root directory                            |
| `--versionToRelease`     | **required**           | Version number (e.g., 1.2.0)                      |
| `--unreleasedVersionDir` | `unreleased`           | Unreleased directory                              |
| `--inputDir`             | `changelog`            | Input directory                                   |
| `--outputFile`           | `CHANGELOG.md`         | Output filename                                   |
| `--configFile`           | `logchange-config.yml` | Configuration file                                |
| `--changesXml`           | `false`                | Generate XML changes file                         |
| `--outputFileXml`        | `changes.xml`          | XML output filename                               |
| `--releaseDate`          | `today`                | `none` `today` or any date in format `yyyy-MM-dd` |

**Examples:**
```bash
# Standard release
logchange release --versionToRelease 1.2.0

# Release with XML generation
logchange release --versionToRelease 1.2.0 --changesXml

# Custom unreleased directory
logchange release --versionToRelease 1.2.0 --unreleasedVersionDir unreleased-1.2.0
```

### logchange aggregate

Aggregate changelogs from multiple projects.

```bash
logchange aggregate [options]
```

| Option               | Default                | Description            |
|----------------------|------------------------|------------------------|
| `--path, -p`         | current directory      | Project root directory |
| `--aggregateVersion` | **required**           | Version to aggregate   |
| `--inputDir`         | `changelog`            | Input directory        |
| `--configFile`       | `logchange-config.yml` | Configuration file     |

**Examples:**
```bash
# Aggregate released version
logchange aggregate --aggregateVersion 2.1.0

# Aggregate unreleased changes
logchange aggregate --aggregateVersion unreleased
```

### logchange archive

Archive old versions to reduce directory clutter.

```bash
logchange archive [options]
```

| Option         | Default                | Description                        |
|----------------|------------------------|------------------------------------|
| `--path, -p`   | current directory      | Project root directory             |
| `--version`    | **required**           | Archive versions up to (inclusive) |
| `--inputDir`   | `changelog`            | Input directory                    |
| `--configFile` | `logchange-config.yml` | Configuration file                 |

## Maven Plugin Goals

### Configuration

```xml
<plugin>
    <groupId>dev.logchange</groupId>
    <artifactId>logchange-maven-plugin</artifactId>
    <version>1.21.1</version>
    <configuration>
        <inputDir>changelog</inputDir>
        <outputFile>CHANGELOG.md</outputFile>
        <unreleasedVersionDir>unreleased</unreleasedVersionDir>
        <configFile>logchange-config.yml</configFile>
    </configuration>
</plugin>
```

### Goals

| Goal                  | Description          | Command                   |
|-----------------------|----------------------|---------------------------|
| `logchange:init`      | Initialize project   | `mvn logchange:init`      |
| `logchange:add`       | Add new entry        | `mvn logchange:add`       |
| `logchange:example`   | Create example entry | `mvn logchange:example`   |
| `logchange:generate`  | Generate changelog   | `mvn logchange:generate`  |
| `logchange:lint`      | Validate entries     | `mvn logchange:lint`      |
| `logchange:release`   | Create release       | `mvn logchange:release`   |
| `logchange:aggregate` | Aggregate projects   | `mvn logchange:aggregate` |
| `logchange:archive`   | Archive versions     | `mvn logchange:archive`   |

You can also use the following full syntax if you don't want to add logchange to `pom.xml`:
```bash
mvn dev.logchange:logchange-maven-plugin:init
```


### Maven Properties

| Property           | Default       | Description             |
|--------------------|---------------|-------------------------|
| `empty`            | `false`       | Create empty entry      |
| `fileName`         | asked         | Entry filename, required with `batchMode` and `empty` |
| `skipIfFileAlreadyExists` | `false` | Do not fail when the file exists |
| `versionToRelease` | version from `pom.xml` | Version to release |
| `releaseDate`      | `today`       | `none`, `today` or `yyyy-MM-dd` |
| `aggregateVersion` |               | Version for aggregation |
| `changesXml`       | `false`       | Generate changes.xml    |
| `outputFileXml`    | `changes.xml` | XML output file         |
| `version`          |               | Version for archiving   |

**Examples:**
```bash
# Empty entry with custom name
mvn logchange:add -Dempty -DfileName=001-my-feature.yml

# Release with XML generation
mvn logchange:release -DchangesXml -DoutputFileXml=maven-changes.xml

# Aggregate specific version
mvn logchange:aggregate -DaggregateVersion=2.1.0

# Archive up to version
mvn logchange:archive -Dversion=1.5.0
```

## Gradle Plugin Tasks

### Configuration

```groovy
logchange {
    rootPath = "."
    inputDir = "changelog"
    unreleasedVersionDir = "unreleased"
    outputFile = "CHANGELOG.md"
    configFile = "logchange-config.yml"
    generateChangesXml = false
    xmlOutputFile = "changes.xml"
    releaseDate = "today"
}
```

### Tasks

| Task                 | Description                                |
|----------------------|--------------------------------------------|
| `logchangeInit`      | Initialize directory structure             |
| `logchangeAdd`       | Creates new YML entry file                 |
| `logchangeExample`   | Creates pre-filled example entry           |
| `logchangeGenerate`  | Generates changelog from entries           |
| `logchangeLint`      | Validates YML files and config             |
| `logchangeRelease`   | Creates release by moving unreleased files |
| `logchangeArchive`   | Archives released versions                 |
| `logchangeAggregate` | Aggregates projects (since 1.21.1, older versions make a release instead) |

**Examples:**
```bash
# Basic tasks
./gradlew logchangeInit
./gradlew logchangeAdd
./gradlew logchangeGenerate

# Release the version of the project, or the one you give
./gradlew logchangeRelease
./gradlew logchangeRelease --versionToRelease 1.2.0

# Archive up to version
./gradlew logchangeArchive --version 1.5.0

# Aggregate projects
./gradlew logchangeAggregate --aggregateVersion 2.1.0
```

## YAML Entry Format

### Complete Field Reference

```yaml
# Optional comment
# This file is used by logchange tool to generate CHANGELOG.md 🌳 🪓 => 🪵
# Visit https://github.com/logchange/logchange and leave a star 🌟

# Required fields
title: "Brief description of the change"
type: "added"  # See entry types below

# Optional fields
authors:
  - name: "Author Full Name"
    nick: "github-username"
    url: "https://github.com/github-username"

modules:
  - "module-name"
  - "another-module"

merge_requests:
  - 123
  - 456

issues:
  - 789
  - 101112

links:
  - name: "External Reference"
    url: "https://example.com/reference"
  - name: "JIRA-123"
    url: "https://company.atlassian.net/browse/JIRA-123"

important_notes:
  - "Important information for users"
  - "Migration steps required"
  - "Breaking change details"

configurations:
  - type: "environment variable"
    action: "add"  # add/update/delete
    key: "CONFIG_KEY"
    default_value: "default_value"
    description: "Configuration description"
    more_info: "Additional details with [links](https://example.com)"
  - type: "application.properties"
    action: "update"
    key: "app.feature.enabled"
    default_value: true
    description: "Enable new feature"
```

### Entry Types

| Type                | Description                       | When to Use                          |
|---------------------|-----------------------------------|--------------------------------------|
| `added`             | New features                      | New functionality added              |
| `changed`           | Changes to existing functionality | Modified behavior                    |
| `deprecated`        | Features marked for removal       | Features to be removed in future     |
| `removed`           | Removed features                  | Features that were removed           |
| `fixed`             | Bug fixes                         | Bug corrections                      |
| `security`          | Security fixes                    | Vulnerability fixes                  |
| `dependency_update` | Dependency updates                | Library/framework updates            |
| `other`             | Other changes                     | Changes not fitting other categories |

### Field Validation Rules

| Field             | Type   | Required | Validation                                     |
|-------------------|--------|----------|------------------------------------------------|
| `title`           | String | ✅        | Non-empty string                               |
| `authors`         | Array  | ❌        | Objects with name, nick and url fields         |
| `type`            | String | ✅        | Must match configured entry types              |
| `modules`         | Array  | ❌        | Array of strings                               |
| `merge_requests`  | Array  | ❌        | Array of integers                              |
| `issues`          | Array  | ❌        | Array of integers                              |
| `links`           | Array  | ❌        | Objects with name and url fields               |
| `important_notes` | Array  | ❌        | Array of strings                               |
| `configurations`  | Array  | ❌        | Objects with required type, action, key fields |

## Configuration Reference

### Complete logchange-config.yml

```yaml
# This file configures logchange tool 🌳 🪓 => 🪵 
# Visit https://github.com/logchange/logchange and leave a star 🌟

changelog:
  # Optional heading for the changelog
  heading: |
    Custom heading text that appears at the top of CHANGELOG.md
    
    Can contain markdown and multiple lines.

  # Custom entry types. They replace the default ones, so list all types you want to use
  entryTypes:
    - key: "feature"
      order: 1
    - key: "bugfix"
      order: 2
    - key: "improvement" 
      order: 3
    - key: "breaking"
      order: 4

  # Customize display labels
  labels:
    unreleased: "Unreleased"
    important_notes: "Important Notes"
    
    types:
      # Labels for entry type sections
      entryTypesLabels:
        feature: "New features"
        bugfix: "Bug fixes"
        improvement: "Improvements"
        breaking: "Breaking changes"
      
      # Pluralization for change counts
      number_of_changes:
        singular: "change"
        plural: "changes"
    
    # Configuration section labels
    configuration:
      heading: "Configuration Changes"
      type: "Type"
      actions:
        add: "Added"
        update: "Updated"
        delete: "Deleted"
      with_default_value: "with default value"
      description: "Description"

  # Template customization
  templates:
    # Entry format template
    entry: "${prefix}${title} ${merge_requests} ${issues} ${links} ${authors}"
    
    # Author format template
    author: "([${name}](${url}) @${nick})"
    
    # Version summary templates (generated files)
    # Every file listed here has to exist in changelog/.templates/
    version_summary_templates:
      - path: "release-notes.html"
      - path: "version-summary.json"
    
    # Full changelog templates
    changelog_templates:
      - path: "changelog.html"
      - path: "changelog.xml"

entry:
  # Comment at the top of every new entry (since 1.19.16)
  banner: true

# Project aggregation configuration
aggregates:
  projects:
    - name: "project-name"
      url: "https://github.com/org/project/archive/main.tar.gz"
      type: "tar.gz"  # Currently only tar.gz supported
      input_dir: "changelog"
    - name: "another-project"
      url: "https://github.com/org/another/archive/master.tar.gz"
      type: "tar.gz"
      input_dir: "docs/changelog"
      headers:  # Optional, HTTP headers sent when downloading the archive (since 1.21.0)
        Authorization: "Bearer ${CHANGELOG_TOKEN}"  # Replaced with the value of environment variable CHANGELOG_TOKEN
```

See [Private Repositories](usage.md#private-repositories) for GitHub and GitLab examples of `headers`.

### Template Variables

#### Entry Template Variables

| Variable            | Description                       | Example Output                       |
|---------------------|-----------------------------------|--------------------------------------|
| `${prefix}`         | Project name prefix (aggregation) | `**MyProject** - `                   |
| `${title}`          | Entry title                       | `Add user authentication`            |
| `${merge_requests}` | Formatted merge request links     | `!123 !456`                          |
| `${issues}`         | Formatted issue links             | `#789 #101112`                       |
| `${links}`          | Formatted external links          | `[JIRA-123](https://...)`            |
| `${authors}`        | Formatted author information      | `([John Doe](https://...) @johndoe)` |

#### Author Template Variables

| Variable  | Description            |
|-----------|------------------------|
| `${name}` | Author full name       |
| `${nick}` | Author nickname/handle |
| `${url}`  | Author profile URL     |

## Template System

See the [Templating Guide](templates.md) for examples and all available data.

## File Structure

### Standard Directory Layout

```
project-root/
├── changelog/
│   ├── logchange-config.yml          # Configuration
│   ├── .templates/                   # Custom templates
│   │   ├── release-notes.html
│   │   └── version-summary.json
│   ├── unreleased/                   # Pending changes
│   │   ├── new-feature.yml
│   │   └── bug-fix.yml
│   ├── unreleased-1.2.0/            # Version-specific unreleased
│   │   └── hotfix-security.yml
│   ├── v1.0.0/                      # Released version
│   │   ├── release-date.txt
│   │   ├── version-summary.md
│   │   ├── feature-auth.yml
│   │   └── bugfix-login.yml
│   ├── v1.1.0/
│   │   └── ...
│   └── archive.md                    # Historical changelog
└── CHANGELOG.md                      # Generated changelog
```

### Generated Files

#### release-date.txt
```
2026-12-27
```

#### version-summary.md
```markdown
[1.4.0] - 2026-12-27
--------------------

### Important notes

- Set OAUTH_CLIENT_ID before upgrading

### Added (1 change)

- Sign in with Google and GitHub !128 #97 ([Anna](https://github.com/anna-dev) @anna-dev)
```
