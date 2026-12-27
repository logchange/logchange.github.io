---
description: Daily work with logchange. Write entries, check them in CI, release versions, change labels and join release notes of many projects.
---

# logchange Usage Guide

Examples use the CLI. The same commands work in [Docker, Maven and Gradle](getting-started.md): `logchange lint` is `mvn logchange:lint` and `./gradlew logchangeLint`.

## Basic Workflow

### 1. Development Phase

During development, create changelog entries for each significant change:

```bash
# Interactive entry creation (recommended)
logchange add

# Or create manually
touch changelog/unreleased/new-feature.yml
```

### 2. Review Phase

Validate your entries before merging:

```bash
# Check syntax and structure
logchange lint
```

### 3. Release Phase

When ready to release:

```bash
# Create release and generate changelog
logchange release --versionToRelease 1.4.0
```

## YAML Entry Format

### Basic Structure

```yaml
# This file is used by logchange tool to generate CHANGELOG.md 🌳 🪓 => 🪵
# Visit https://github.com/logchange/logchange and leave a star 🌟
title: Description of the change
authors:
  - name: Author Name
    nick: github-handle
    url: https://github.com/github-handle
type: added  # added/changed/deprecated/removed/fixed/security/dependency_update/other
merge_requests:
  - 123
issues:
  - 456
```

### Complete Example

```yaml
title: Add user authentication with OAuth2 support
authors:
  - name: John Doe
    nick: johndoe
    url: https://github.com/johndoe
  - name: Jane Smith
    nick: janesmith
    url: https://github.com/janesmith
modules:
  - authentication
  - security
merge_requests:
  - 145
  - 146
issues:
  - 234
  - 235
links:
  - name: OAuth2 Specification
    url: https://oauth.net/2/
  - name: Security Audit Report
    url: https://internal.company.com/audit-123
type: added
important_notes:
  - "Requires database migration: run `migrate-auth-tables.sql`"
  - "Update environment variables: add OAUTH_CLIENT_ID and OAUTH_CLIENT_SECRET"
configurations:
  - type: environment variable
    action: add
    key: OAUTH_CLIENT_ID
    default_value: ""
    description: OAuth2 client identifier
    more_info: "Contact DevOps team for production values"
  - type: application.properties
    action: add
    key: auth.oauth.enabled
    default_value: true
    description: Enable OAuth2 authentication
```

### Field Reference

| Field | Required | Description |
|-------|----------|-------------|
| `title` | ✅ | Brief description of the change |
| `type` | ✅ | Change category |
| `authors` | ❌ | List of contributors |
| `modules` | ❌ | Affected project modules |
| `merge_requests` | ❌ | Related MR/PR numbers |
| `issues` | ❌ | Related issue numbers |
| `links` | ❌ | External references |
| `important_notes` | ❌ | Critical information for users |
| `configurations` | ❌ | Configuration changes |

## Configuration

### logchange-config.yml

`logchange init` creates `changelog/logchange-config.yml`. You can change everything in it, or remove what you do not need:

```yaml
# This file configures logchange tool 🌳 🪓 => 🪵 
changelog:
  heading: "Custom heading for your changelog"
  
  # Custom entry types. They replace the default ones, so list all types you want to use
  entryTypes:
    - key: feature
      order: 1
    - key: bugfix
      order: 2
    - key: improvement
      order: 3
    - key: breaking
      order: 4
  
  labels:
    unreleased: "🚀 Unreleased"
    important_notes: "⚠️ Important Notes"
    types:
      entryTypesLabels:
        feature: "✨ New Features"
        bugfix: "🐛 Bug Fixes" 
        improvement: "🔧 Improvements"
        breaking: "💥 Breaking Changes"
      number_of_changes:
        singular: "change"
        plural: "changes"
    
    configuration:
      heading: "⚙️ Configuration Changes"
      type: "Type"
      actions:
        add: "➕ Added"
        update: "🔄 Updated" 
        delete: "➖ Removed"
      with_default_value: "with default value"
      description: "Description"
  
  templates:
    entry: "${prefix}${title} ${merge_requests} ${issues} ${links} ${authors}"
    author: "([${name}](${url}) @${nick})"

# Set to false to create entries without the comment at the top (since 1.19.16)
entry:
  banner: true
```

### Template Variables

Available variables for entry templates:

- `${prefix}` - Project name prefix (for aggregated changelogs)
- `${title}` - Entry title
- `${merge_requests}` - Formatted MR/PR links (!123)
- `${issues}` - Formatted issue links (#456)
- `${links}` - External links
- `${authors}` - Formatted author information

## Advanced Features

### Modules

Say which part of the project the change is about:

```yaml
title: Update database connection pooling
modules:
  - database
  - performance
type: changed
```

The name of the module is shown before the title. An entry with several modules is repeated for each of them:

```markdown
- **database** - Update database connection pooling
- **performance** - Update database connection pooling
```

### Version Summaries

Each release creates a `version-summary.md` file, ready to use as the description of a GitHub or GitLab release:

```bash
# After release, find summary at:
cat changelog/v1.2.0/version-summary.md
```

### Custom Templates

To generate release notes in HTML or any other format, see the [Templating Guide](templates.md).

### Archives

Move old changelog content to archives:

```bash
# Archive versions up to v1.5.0
logchange archive --version 1.5.0
```

The content of these versions moves to `changelog/archive.md`, and their directories are deleted. `CHANGELOG.md` still contains them.

### Changelog Aggregation

When several projects make up one product, you can join their notes for a version that all of them released. The result is `changelog/v2.1.0/version-summary.md`, `CHANGELOG.md` does not change. List the projects in the configuration:

```yaml
# logchange-config.yml
aggregates:
  projects:
    - name: mobile-app-ios
      url: https://github.com/company/mobile-app-ios/archive/main.tar.gz
      type: tar.gz
      input_dir: changelog
    - name: mobile-app-android  
      url: https://github.com/company/mobile-app-android/archive/main.tar.gz
      type: tar.gz
      input_dir: changelog
```

```bash
# Generate aggregated changelog for version 2.1.0
mvn logchange:aggregate -DaggregateVersion=2.1.0
```

#### Private Repositories

> Available since logchange 1.21.0

When the `url` requires authentication, add `headers` to the project. They are sent as HTTP headers when downloading the
archive. Keep tokens in environment variables and reference them as `${NAME}`, never write them directly in
`logchange-config.yml`. Variables are replaced only in values of `headers`. Never put a token in the `url`, because it
is printed in the logs.

**GitHub** - use the API url (`main` at the end is the branch) and a token with read access to the repository contents:

```yaml
aggregates:
  projects:
    - name: backend
      url: https://api.github.com/repos/my-org/backend/tarball/main
      type: tar.gz
      input_dir: changelog
      headers:
        Authorization: Bearer ${CHANGELOG_TOKEN}
```

The `GITHUB_TOKEN` created automatically by GitHub Actions has access only to the repository of the workflow. To
aggregate other private repositories, use a personal access token or a GitHub App token, save it as a secret and pass it
to the step with `env`.

**GitLab** - use the API url (`42` is the project id) and a token with the `read_api` scope:

```yaml
aggregates:
  projects:
    - name: backend
      url: https://gitlab.com/api/v4/projects/42/repository/archive.tar.gz?sha=main
      type: tar.gz
      input_dir: changelog
      headers:
        PRIVATE-TOKEN: ${CHANGELOG_TOKEN}
```

In GitLab CI/CD you can use `JOB-TOKEN: ${CI_JOB_TOKEN}` instead, if the aggregated project allows access with a job
token from your project and the user who runs the pipeline has access to the aggregated project.

Good to know:

- Always use an `https` url. With `http` the token is sent unencrypted, even if the server then redirects to `https`
- The command fails when an environment variable used in `headers` is not set or is empty
- Environment variables are read only by the `aggregate` command, other commands work without them
- Headers are not sent to another host or port when the server redirects the download, and a redirect to another
  protocol (e.g. from `http` to `https`) fails
- `logchange-config.yml` decides which environment variables are sent and where, so do not run `aggregate` with secrets
  on a configuration from an untrusted source (e.g. a pull request from a fork)
- Do not publish logs of `gradle --debug`, they contain values of the headers

## Multi-Version Development

### Dedicated Unreleased Directories

For parallel version development, use version-specific unreleased directories:

```bash
changelog/
├── unreleased-1.3.7/     # Changes for v1.3.7
├── unreleased-1.4.0/     # Changes for v1.4.0
├── unreleased/           # Default unreleased changes
```

When releasing v1.3.7, logchange looks for `unreleased-1.3.7` first, then falls back to `unreleased`.

### Branch Management

**❌ Don't do this:**
```bash
# Two branches with same unreleased directory
git checkout feature-branch-1.1
# Add entries to changelog/unreleased/
git checkout feature-branch-1.2  
# Add entries to changelog/unreleased/
git merge feature-branch-1.1  # ← Creates combined release!
```

**✅ Do this instead:**
```bash
git checkout feature-branch-1.1
# Add entries to changelog/unreleased-1.1/
git checkout feature-branch-1.2
# Add entries to changelog/unreleased-1.2/
```

## CI/CD Integration

### Check entries in pull requests

`logchange lint` fails when an entry has a syntax error, an empty title or an unknown type.

=== "GitHub Actions"

    ```yaml title=".github/workflows/changelog.yml"
    name: Changelog
    on: [pull_request]

    jobs:
      changelog:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v7
            with:
              fetch-depth: 0
          - name: Check entries
            run: docker run --rm -v "$PWD:/code" logchange/logchange:1.21.0 logchange lint
          # Remove this step if not every pull request needs an entry
          - name: Require a new entry
            if: ${{ !startsWith(github.head_ref, 'release-') }}
            run: git diff --name-only --diff-filter=A "origin/$GITHUB_BASE_REF...HEAD" | grep '^changelog/unreleased'
    ```

=== "GitLab CI/CD"

    ```yaml title=".gitlab-ci.yml"
    changelog:
      stage: test
      image: logchange/logchange:1.21.0
      script:
        - logchange lint
      rules:
        - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    ```

### Release from CI

[valhalla](../valhalla/index.md) can do the whole release after you push a `release-1.4.0` branch. The files to copy for GitHub Actions and GitLab are in [Use them together](../../together.md).

### Release by hand

```bash
logchange release --versionToRelease 1.4.0
git add changelog CHANGELOG.md
git commit -m "Release 1.4.0"
git tag 1.4.0
git push origin HEAD 1.4.0
gh release create 1.4.0 --notes-file changelog/v1.4.0/version-summary.md
```

## Best Practices

### File Naming

Any unique name works. The number of the issue or the name of the branch is a good choice, because two people will not use the same one:

```text
123-user-authentication.yml
fix-login-validation.yml
```

### Entry Content

**Good titles:**
- "Add OAuth2 authentication support"
- "Fix memory leak in connection pooling"
- "Improve error handling in user registration"

**Avoid:**
- "Updates" (too vague)
- "Bug fixes" (not specific)
- "Minor changes" (not descriptive)

### Team Workflow

1. Remind about the entry in the pull request template:

    ```markdown
    - [ ] I added an entry in `changelog/unreleased/`
    ```

2. Review the entry together with the code. It is the text your users will read.
3. Check entries in CI and let CI make the release.

!!! tip

    `logchange example` creates an entry with all fields filled in, a good starting point to edit.
