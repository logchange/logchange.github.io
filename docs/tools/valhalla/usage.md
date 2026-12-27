---
description: Release types, shared configuration, variables and ready recipes for Maven and Node.js projects released with valhalla.
---

# valhalla Usage Guide

This page assumes that you have the [first release](getting-started.md) behind you.

## Start a release

### From a branch

```bash
git switch -c release-2.1.0
git push origin release-2.1.0
```

The version is everything after the prefix, so `release-2.1.0-RC1` releases `2.1.0-RC1`.

### From a variable in GitLab

Set `VALHALLA_RELEASE_CMD` to the same text you would use as the branch name, for example `release-2.1.0`, when you start a pipeline by hand. It takes precedence over the branch name. The job needs one more rule:

```yaml title=".gitlab-ci.yml"
rules:
  - if: $VALHALLA_RELEASE_CMD =~ /^release-/
```

!!! warning "Commits go to the branch on which you start the pipeline"

    If this is the default branch, set `enabled: False` in [`merge_request`](reference.md#merge_request). There is nothing to merge then, and valhalla would fail when creating the merge request.

### With the version taken from the project

Let valhalla read the version instead of typing it. Push a branch named just `release-` and add to `valhalla.yml`:

```yaml
version:
  from_command: "mvn help:evaluate -Dexpression=project.version -q -DforceStdout | sed 's/-SNAPSHOT//'"
```

## Release types

Each file that matches `valhalla-<type>.yml` is a separate process with its own branch prefix:

| File | Branch |
|------|--------|
| `valhalla.yml` | `release-2.1.0` |
| `valhalla-hotfix.yml` | `release-hotfix-2.0.1` |
| `valhalla-preview.yml` | `release-preview-2.2.0` |

A hotfix that skips preparing the next version and goes to its own target branch:

```yaml title="valhalla-hotfix.yml"
git_host: gitlab

commit_before_release:
  enabled: True
  msg: "Hotfix {VERSION}"
  before:
    - npm version {VERSION} --no-git-tag-version

release:
  description:
    from_command: "cat hotfix-notes.md"

merge_request:
  enabled: True
  title: "Hotfix {VERSION}"
  target_branch: production
```

In a monorepo use the same mechanism per component: `valhalla-frontend.yml` starts with `release-frontend-1.2.3`.

## Configuration inheritance

Keep the common part in one file and point to it from every repository:

```yaml title="valhalla-base.yml in a shared repository"
git_host: gitlab

commit_before_release:
  enabled: True
  msg: "Release {VERSION} of {PROJECT}"
  before:
    - logchange release --versionToRelease {VERSION}

release:
  description:
    from_command: "cat changelog/v{VERSION}/version-summary.md"
```

```yaml title="valhalla.yml in a project"
extends:
  - https://raw.githubusercontent.com/company/configs/main/valhalla-base.yml

variables:
  PROJECT: "billing"
```

Rules:

- You can extend from one URL, and the parent's own `extends` is ignored.
- Values from the project replace values from the parent.
- Lists are replaced, not joined. If the project defines `before`, the parent's commands do not run.

## Variable system

Write a variable as `{NAME}`. valhalla looks for it in this order:

1. [Predefined variables](reference.md#predefined-variables), such as `{VERSION}`
2. Your own, from `variables`
3. Environment variables, including the ones from GitLab CI/CD and GitHub Actions

```yaml
variables:
  CHART: "charts/shop"

commit_before_release:
  enabled: True
  msg: "Release {VERSION}"
  before:
    - "sed -i 's/^version:.*/version: {VERSION}/' {CHART}/Chart.yaml"
```

An unknown variable stays in the text as it is, for example `{TYPO}`.

!!! warning "Write secrets as `$NAME`, not `{NAME}`"

    valhalla writes the values of all `{NAME}` variables to the job log and hides only `VALHALLA_TOKEN`. The rest depends on your CI: GitHub hides secrets and GitLab hides masked variables, but only when they are printed unchanged. Bash reads `$NAME` by itself, so the log contains just the name. `${NAME}` is not safe, because valhalla replaces the `{NAME}` inside it.

    Use valhalla 1.15.1 or newer. Older versions also published commands with these values in comments in the pull request.

## Recipes

### Maven with logchange

This is how [logchange](https://github.com/logchange/logchange/blob/main/valhalla.yml) is released. The second commit sets the next `-SNAPSHOT` version:

```yaml title="valhalla.yml"
git_host: github

commit_before_release:
  enabled: True
  msg: "Preparation for releasing version {VERSION}"
  before:
    - mvn versions:set -DnewVersion={VERSION}
    - mvn versions:commit
    - logchange release --versionToRelease {VERSION}

release:
  description:
    from_command: "cat changelog/v{VERSION}/version-summary.md"

commit_after_release:
  enabled: True
  msg: "[CI SKIP] Preparation for next release iteration"
  before:
    - mvn build-helper:parse-version versions:set -DnewVersion=\${parsedVersion.majorVersion}.\${parsedVersion.minorVersion}.\${parsedVersion.nextIncrementalVersion}-SNAPSHOT versions:commit

merge_request:
  enabled: True
  title: "Releasing version {VERSION} and preparation for next iteration"
```

### Node.js

The image contains Node.js, npm and pnpm:

```yaml title="valhalla.yml"
git_host: gitlab

commit_before_release:
  enabled: True
  msg: "Release {VERSION}"
  before:
    - npm version {VERSION} --no-git-tag-version

release:
  description:
    from_command: "echo 'Release {VERSION}'"
```

### Attach files to a GitHub release

```yaml
commit_before_release:
  enabled: True
  msg: "Release {VERSION}"
  before:
    - ./build.sh {VERSION}

release:
  description:
    from_command: "echo 'Release {VERSION}'"
  assets:
    files:
      - "dist/*.zip"
```

Add `dist/` to `.gitignore`, otherwise the files are committed too.

### Notify a chat

```yaml
commit_after_release:
  enabled: True
  msg: "Release {VERSION} finished"
  before:
    - 'wget -q -O /dev/null --header "Content-Type: application/json" --post-data "{\"text\": \"Released {VERSION}\"}" "$CHAT_WEBHOOK_URL"'
```

`CHAT_WEBHOOK_URL` is a masked CI variable in this example. In GitHub Actions pass it to the job in `env`. The image has `wget`, but not `curl`.

## Good to know

- **What is in the image.** Bash, Git with LFS, `wget`, Maven on Java 8, Node.js, npm, pnpm, Python 3 and the logchange CLI. There is no Docker. If a step needs something else, build your own image on top of `logchange/valhalla` or do the work in another job.
- **What gets committed.** All new and changed files that are not in `.gitignore`. Add build output and caches there, also `.m2/`.
- **Each command is a separate shell.** `cd` does not carry over to the next line. Join commands with `&&` or use a multi-line block.
- **A failing command in `before` stops the release.** Nothing after it runs. A failing `from_command` in `release.description` does not: the release is created with an empty description.
