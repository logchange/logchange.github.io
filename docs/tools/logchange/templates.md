---
description: Generate release notes and changelogs in your own format, such as HTML, with Jinja templates in logchange.
---

# Templating Guide

`CHANGELOG.md` and `version-summary.md` have a format that suits most projects. When you need another one, for example HTML for a website or shorter notes for a chat, add a template.

If you only want to change labels or the format of a single line, you do not need a template. See [Configuration](usage.md#configuration).

## Quick start

**1.** Create `changelog/.templates/release-notes.html`:

```jinja title="changelog/.templates/release-notes.html"
<h2>Version {{ version.version }}, {{ version.releaseDateTime }}</h2>
{% for group in version.entriesGroups %}
{% if group.notEmpty %}
<h3>{{ group.type.key | capitalize }}</h3>
<ul>
{% for entry in group.entries %}
  <li>{{ entry.title.value }}</li>
{% endfor %}
</ul>
{% endif %}
{% endfor %}
```

**2.** Add it to the configuration:

```yaml title="changelog/logchange-config.yml"
changelog:
  templates:
    version_summary_templates:
      - path: release-notes.html
```

**3.** Run `logchange generate`, `mvn logchange:generate` or `./gradlew logchangeGenerate`. The result is in the directory of every version:

```html title="changelog/v1.4.0/release-notes.html"
<h2>Version 1.4.0, 2026-12-27</h2>
<h3>Added</h3>
<ul>
  <li>Sign in with Google and GitHub</li>
</ul>
```

## Two kinds of templates

| Option | Rendered | Result |
|--------|----------|--------|
| `version_summary_templates` | once for every version | `changelog/vX.Y.Z/<file name>` |
| `changelog_templates` | once for the whole project | `<file name>` next to `CHANGELOG.md` |

Paths are relative to `changelog/.templates/`. The result has the same name as the template, so name it `release-notes.html`, not `release-notes.html.j2`. A template called `version-summary.md` or `CHANGELOG.md` replaces the default file.

## Example: version summary in Markdown

```jinja title="changelog/.templates/my-version-summary.md"
# Release {{ version.version }} ({{ version.releaseDateTime }})
{% for entry in version.entries %}
{% for note in entry.importantNotes %}

> **Important:** {{ note.value }}
{% endfor %}
{% endfor %}
{% for group in version.entriesGroups %}
{% if group.notEmpty %}

## {{ group.type.key | capitalize }}

{% for entry in group.entries %}
- {{ entry.title.value }}{% for issue in entry.issues %} #{{ issue }}{% endfor %}

{% endfor %}
{% endif %}
{% endfor %}
{% if version.configurations %}

## Configuration changes

| Key | Action | Default value | Description |
| --- | --- | --- | --- |
{% for cfg in version.configurations %}
| `{{ cfg.key }}` | {{ cfg.action.action }} | `{{ cfg.defaultValue }}` | {{ cfg.description }} |
{% endfor %}
{% endif %}
```

## Example: the whole changelog

```jinja title="changelog/.templates/my-changelog.md"
# Changelog
{% for v in changelog.versions %}

## {{ v.version }}{% if v.releaseDateTime %} ({{ v.releaseDateTime }}){% endif %}


{% for entry in v.entries %}
- **{{ entry.type.key }}**: {{ entry.title.value }}
{% endfor %}
{% endfor %}
```

```yaml title="changelog/logchange-config.yml"
changelog:
  templates:
    changelog_templates:
      - path: my-changelog.md
```

## Available data

Templates use [Jinjava](https://github.com/HubSpot/jinjava), which supports most of the Jinja2 syntax. The inline form `for ... if ...` does not work, put an `if` inside the loop.

!!! note "Templates in the CLI and the Docker image"

    They work since logchange 1.21.1, with two differences from the Maven and Gradle plugins:

    - Some Java methods of lists and numbers fail, for example `entry.getIssues().size()` or `issue.toString()`. Use filters: `entry.issues | length`, `issue | string`.
    - Only the English locale works. With any other, names of months and days stay English and numbers look like `1,234.5`. Dates made only of digits, such as `%d.%m.%Y`, are not affected.

A version summary gets the object `version`, a changelog template gets `changelog` with the list `changelog.versions`.

| Expression | Content |
|------------|---------|
| `version.version` | Number of the version |
| `version.releaseDateTime` | Release date |
| `version.entries` | All entries of the version |
| `version.entriesGroups` | Entries grouped by type: `group.type.key`, `group.entries`, `group.notEmpty` |
| `version.configurations` | Configuration changes: `type`, `key`, `defaultValue`, `description`, `moreInfo`, `action.action` |

Each entry has:

| Expression | Content |
|------------|---------|
| `entry.title.value` | Title |
| `entry.type.key` | Type, for example `added` |
| `entry.issues` | List of issue numbers |
| `entry.mergeRequests` | List of merge requests |
| `entry.authors` | List of authors |
| `entry.links` | List of links |
| `entry.modules` | List of modules |
| `entry.importantNotes` | Important notes, text in `note.value` |
| `entry.configurations` | Configuration changes, as above |

The full model is in the [source code](https://github.com/logchange/logchange/tree/main/logchange-core/src/main/java/dev/logchange/core/domain/changelog/model). Are you missing something? [Open an issue](https://github.com/logchange/logchange/issues).
