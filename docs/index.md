---
title: Changelogs, releases and monitoring without the busywork
description: Open-source tools that write your changelog without merge conflicts, release your software from a single branch and show which services are up.
hide:
  - navigation
  - toc
---

<div class="lc-hero" markdown>

# The boring parts of a release, done for you

Small open-source tools: one writes your changelog, one ships the version, one shows what is running and what is down. Start with the one that fixes today's problem.

[Try logchange](tools/logchange/getting-started.md){ .md-button .md-button--primary }
[See a complete release setup](together.md){ .md-button }

</div>

<p class="lc-usedby" markdown>
**logchange keeps the changelogs of** [Apache Solr](https://github.com/apache/solr/blob/main/dev-docs/changelog.adoc) and [Kroxylicious](https://github.com/kroxylicious/kroxylicious/blob/main/DEV_GUIDE.md). The changelog of Solr 10.0.0 alone was put together from [267 separate entries](https://github.com/apache/solr/tree/main/changelog/v10.0.0).
</p>

## You have resolved this conflict before

Two pull requests, one `CHANGELOG.md`, the same line. With logchange every change is its own file, so there is nothing left to conflict.

<div class="grid" markdown>

```text title="Before: CHANGELOG.md"
## Unreleased

### Added
<<<<<<< HEAD
- CSV export for large accounts
=======
- Sign in with Google and GitHub
>>>>>>> feature/oauth-login
```

```yaml title="After: changelog/unreleased/oauth-login.yml"
title: Sign in with Google and GitHub
type: added
authors:
  - name: Anna
    nick: anna-dev
    url: https://github.com/anna-dev
merge_requests:
  - 128
```

</div>

On release day one command collects the files into a changelog people can read:

```bash
logchange release --versionToRelease 1.4.0
```

```markdown title="CHANGELOG.md"
[1.4.0] - 2026-12-27
--------------------

### Added (1 change)

- Sign in with Google and GitHub !128 ([Anna](https://github.com/anna-dev) @anna-dev)

### Fixed (1 change)

- **export** - CSV export no longer times out on large accounts !131 ([Tom](https://github.com/tom-codes) @tom-codes)
```

## See it in the terminal

From installation to a finished `CHANGELOG.md` in about two minutes:

![logchange in the terminal: install, initialize a project, add an entry, generate the changelog and release version 1.0.0](https://raw.githubusercontent.com/logchange/logchange/refs/heads/main/logchange.gif){ loading=lazy width=1100 height=500 }

[Set it up in your project](tools/logchange/getting-started.md)

## Which problem do you want gone?

<div class="grid cards lc-tools" markdown>

-   **"The changelog is always in conflict, or empty"**

    ---

    🪵 **logchange** keeps every change in its own YAML file and builds `CHANGELOG.md` and release notes from them. It works with any language: CLI, Docker, Maven and Gradle.

    [Get to know logchange](tools/logchange/index.md) or [compare ways to stop the conflicts](guides/changelog-merge-conflicts.md)

-   **"Only one person knows how to do a release"**

    ---

    🌌 **valhalla** turns the release checklist into a file. Push a `release-1.4.0` branch and it commits, tags, publishes the release and opens the pull request. GitHub and GitLab.

    [Get to know valhalla](tools/valhalla/index.md) or [release a Maven project in GitLab](guides/gitlab-release-from-branch.md)

-   **"Something is down, but what?"**

    ---

    🗡️ **hofund** makes each Spring Boot application report which databases, APIs and queues it can reach. Grafana draws the live map of your system.

    [Get to know hofund](tools/hofund/index.md) or [compare ways to find a broken connection](guides/spring-boot-connection-monitoring.md)

-   **"Nobody opens the security report"**

    ---

    🛡️ **SecScanner2JUnit** shows GitLab security findings right in the merge request, on the free tier.

    [Get to know SecScanner2JUnit](tools/secscanner2junit/index.md)

</div>

## We release our own tools this way

logchange itself is released with valhalla, and its release notes are written by logchange. Nobody edits a changelog or creates a tag by hand.

```mermaid
flowchart LR
  A["Push branch<br>release-1.4.0"] --> B["valhalla<br>starts in CI"]
  B --> C["logchange<br>builds the notes"]
  C --> D["Tag and release<br>are published"]
  D --> E["Pull request<br>is waiting for you"]
```

See [the result](https://github.com/logchange/logchange/releases), look at [our configuration](https://github.com/logchange/logchange/blob/main/valhalla.yml) or [copy the setup into your project](together.md).

---

Everything here is open source. If a tool saves you an afternoon, a star on [GitHub](https://github.com/logchange) helps others find it. Something missing? [Write to us](about.md).
