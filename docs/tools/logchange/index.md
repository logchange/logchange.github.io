---
title: logchange, a changelog without merge conflicts
description: Keep a changelog without merge conflicts. Every change is a small YAML file, and CHANGELOG.md and release notes are generated from them.
---

# 🪵 logchange

**A changelog your team will really keep, because it never conflicts and nobody has to write it in a hurry on release day.**

<p>
  <a href="https://github.com/logchange/logchange"><img src="https://img.shields.io/github/stars/logchange/logchange" alt="GitHub stars"/></a>
  <a href="https://github.com/logchange/logchange/releases"><img src="https://img.shields.io/github/v/release/logchange/logchange" alt="Latest release"/></a>
  <a href="https://hub.docker.com/r/logchange/logchange"><img src="https://img.shields.io/docker/pulls/logchange/logchange" alt="Docker pulls"/></a>
</p>

![logchange adding an entry in the terminal](https://raw.githubusercontent.com/logchange/logchange/refs/heads/main/logchange.gif){ loading=lazy }

[Add it to your project](getting-started.md){ .md-button .md-button--primary }
[Use it for automatic releases](../../together.md){ .md-button }

## How it works

1. Each change gets its own file in `changelog/unreleased/`, written together with the code and reviewed in the same pull request.
2. `logchange release` moves the files to `changelog/v1.4.0/` and builds `CHANGELOG.md`.
3. The same command writes `version-summary.md`, ready to use as the description of a GitHub or GitLab release.

=== "What you write"

    ```yaml title="changelog/unreleased/oauth-login.yml"
    title: Sign in with Google and GitHub
    authors:
      - name: Anna
        nick: anna-dev
        url: https://github.com/anna-dev
    type: added
    merge_requests:
      - 128
    issues:
      - 97
    important_notes:
      - Set OAUTH_CLIENT_ID before upgrading
    configurations:
      - type: environment variable
        action: add
        key: OAUTH_CLIENT_ID
        default_value: ""
        description: OAuth client identifier
    ```

=== "What your users read"

    ```markdown title="CHANGELOG.md"
    [1.4.0] - 2026-12-27
    --------------------

    ### Important notes

    - Set OAUTH_CLIENT_ID before upgrading

    ### Added (1 change)

    - Sign in with Google and GitHub !128 #97 ([Anna](https://github.com/anna-dev) @anna-dev)

    ### Configuration changes

    | Type: environment variable                                                                                    |
    | ------------------------------------------------------------------------------------------------------------- |
    | <ul><li>Added `OAUTH_CLIENT_ID` with default value: ``</li><li>Description: OAuth client identifier</li></ul> |
    ```

## What you get

- **No conflicts.** Two pull requests never touch the same changelog line.
- **No surprises for operations.** New environment variables and upgrade steps have their own fields, so they do not get lost in a commit message.
- **Checked in CI.** `logchange lint` fails the build when an entry is broken.
- **Any stack.** One binary for Linux (x64), macOS and Windows, a Docker image, and plugins for Maven and Gradle.
- **Your format.** Change labels and entry types, or generate HTML and other files with [Jinja templates](templates.md).
- **Many repositories, one summary.** `logchange aggregate` joins the notes of several projects for one version into a single summary.

## Who uses it

- [Apache Solr](https://github.com/apache/solr/blob/main/dev-docs/changelog.adoc) replaced its single `CHANGES.txt` with logchange entries. Version 10.0.0 has [267 of them](https://github.com/apache/solr/tree/main/changelog/v10.0.0).
- [Kroxylicious](https://github.com/kroxylicious/kroxylicious/blob/main/DEV_GUIDE.md) generates `CHANGELOG.md` on release and rejects pull requests that edit it by hand.
- We use it for [logchange](https://github.com/logchange/logchange/blob/main/CHANGELOG.md) and [hofund](https://github.com/logchange/hofund/blob/master/CHANGELOG.md).

Using it too? [Tell us](https://github.com/logchange/logchange/issues) and we will add your project here.

## Is it for you?

| Choose logchange when | Choose something else when |
|-----------------------|----------------------------|
| people read your changelog: users, support, operations | commit messages are enough for your readers |
| several people work on one repository | you work alone and conflicts do not happen |
| you want changes described by the person who made them | you want notes generated from commits, with no extra file |

Changie, Towncrier and Changesets also keep one file per change. [See how they compare](../../guides/changelog-merge-conflicts.md).

## Next step

[Getting Started](getting-started.md) takes you from an empty project to the first generated changelog. Later, look into the [Usage Guide](usage.md), the [Reference](reference.md) and the [FAQ](faq.md).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). GitLab described [the same conflict problem](https://about.gitlab.com/blog/2018/07/03/solving-gitlabs-changelog-conflict-crisis/) in its own changelog.
