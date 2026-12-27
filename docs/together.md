---
description: Copy a complete release setup for GitHub Actions or GitLab CI. logchange writes the release notes, valhalla publishes the version.
---

# Use them together

This is the setup we use to release logchange. You push a branch, and the changelog, the tag, the release and the pull request make themselves.

```mermaid
flowchart LR
  A["Developers add<br>YAML entries"] --> B["Push branch<br>release-1.4.0"]
  B --> C["valhalla runs<br>logchange release"]
  C --> D["Tag and release<br>with notes"]
  D --> E["hofund shows<br>the version running"]
```

You need two files and one token. The valhalla image already contains the logchange CLI, so there is nothing else to install.

## 1. Collect changes with logchange

Run this once in your repository and commit the result:

```bash
logchange init
logchange generate
```

If you already have a `CHANGELOG.md`, its content moves to `changelog/archive.md`, and `generate` puts it back into the new file.

From now on every pull request adds one file to `changelog/unreleased/`. See [Getting Started](tools/logchange/getting-started.md) if you do not have the CLI yet.

## 2. Describe the release

Create `valhalla.yml` in the root of the repository:

=== "GitHub"

    ```yaml title="valhalla.yml"
    git_host: github

    commit_before_release:
      enabled: True
      msg: "Release {VERSION}"
      before:
        - logchange release --versionToRelease {VERSION}

    release:
      description:
        from_command: "cat changelog/v{VERSION}/version-summary.md"

    merge_request:
      enabled: True
      title: "Release {VERSION}"
    ```

=== "GitLab"

    ```yaml title="valhalla.yml"
    git_host: gitlab

    commit_before_release:
      enabled: True
      msg: "Release {VERSION}"
      before:
        - logchange release --versionToRelease {VERSION}

    release:
      description:
        from_command: "cat changelog/v{VERSION}/version-summary.md"

    merge_request:
      enabled: True
      title: "Release {VERSION}"
    ```

Add your own steps to `before`, for example the command that sets the version in `package.json` or `pom.xml`.

!!! note "Java projects"

    The valhalla image runs Maven on Java 8, and the logchange Maven plugin needs Java 17. Use the `logchange` command, as above, instead of `mvn logchange:release`.

## 3. Run it in CI

=== "GitHub Actions"

    ```yaml title=".github/workflows/release.yml"
    name: Release

    on:
      push:
        branches:
          - 'release-*'

    jobs:
      valhalla:
        if: github.event.created # only when the branch is new, not after commits made by valhalla
        runs-on: ubuntu-latest
        container:
          image: logchange/valhalla:1.15.0
        permissions:
          contents: write
          pull-requests: write
        env:
          VALHALLA_TOKEN: ${{ secrets.VALHALLA_TOKEN }}
        steps:
          - uses: actions/checkout@v7
            with:
              fetch-depth: 0
          - run: |
              git config --global --add safe.directory "$PWD"
              valhalla
    ```

    Save a personal access token or a GitHub App token as the `VALHALLA_TOKEN` secret. The built-in `GITHUB_TOKEN` is not enough if the new tag should start another workflow, for example one that publishes packages: GitHub [does not start workflows](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow) for events made with it.

=== "GitLab CI/CD"

    ```yaml title=".gitlab-ci.yml"
    stages:
      - release

    valhalla:
      stage: release
      image: logchange/valhalla:1.15.0
      dependencies: []
      rules:
        - if: $CI_PIPELINE_SOURCE == "merge_request_event" || $CI_PIPELINE_SOURCE == "schedule"
          when: never
        - if: $CI_COMMIT_BRANCH =~ /^release-/ && $CI_COMMIT_TITLE !~ /VALHALLA SKIP/
      script:
        - git switch -C "$CI_COMMIT_BRANCH" # GitLab checks out a commit, valhalla needs a branch
        - valhalla
    ```

    Create an access token with the `api` and `write_repository` scopes and save it as the masked CI/CD variable `VALHALLA_TOKEN`. If you protect the variable, protect the `release-*` branches too, otherwise the job will not see it.

    If your pipeline has `workflow: rules`, allow `release-*` branches there as well.

## 4. Release

```bash
git switch -c release-1.4.0
git push origin release-1.4.0
```

A moment later you have:

- `CHANGELOG.md` with a new `1.4.0` section
- the tag and the release `1.4.0`, with notes written by your team, not guessed from commit messages
- a pull request back to the main branch, with a comment when the release is ready

Merge the pull request and delete the branch before the next release. valhalla refuses to run two releases at once.

## 5. See it running

For Spring Boot applications add [hofund](tools/hofund/getting-started.md). Every instance then reports its version and the state of its connections, so Grafana shows where 1.4.0 already runs and whether it can reach everything it needs.
