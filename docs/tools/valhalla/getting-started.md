---
description: Set up valhalla on GitHub Actions or GitLab CI/CD and make the first release by pushing a branch.
---

# Getting Started with valhalla

You need a repository on GitHub or GitLab, an access token, and two files to copy. If you want release notes generated from a changelog too, start with the [setup with logchange](../../together.md).

!!! tip "Try it on a test repository first"

    valhalla has no dry-run mode. Every run creates a real tag and a real release.

## 1. Create an access token

=== "GitHub"

    Create a personal access token or a GitHub App token that can write **contents** and **pull requests** in the repository. Save it as the Actions secret `VALHALLA_TOKEN`.

=== "GitLab"

    Create a token with the `api` and `write_repository` scopes. Save it in **Settings > CI/CD > Variables** as `VALHALLA_TOKEN` and mark it as masked. If you also protect it, protect the `release-*` branches, otherwise the job will not see it.

## 2. Describe the release

```yaml title="valhalla.yml"
git_host: github # or gitlab

commit_before_release:
  enabled: True
  msg: "Release {VERSION}"
  before:
    - echo "{VERSION}" > version.txt

release:
  description:
    from_command: "echo 'Release {VERSION}'"

merge_request:
  enabled: True
  title: "Release {VERSION}"
```

Commands in `before` run one after another, and all files they change are committed. Replace the `echo` with what your project needs, for example `npm version {VERSION} --no-git-tag-version`.

If your default branch on GitHub is not `main`, add [`target_branch`](reference.md#target_branch) to `merge_request`.

## 3. Add the CI job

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

=== "GitLab CI/CD"

    ```yaml title=".gitlab-ci.yml"
    stages:
      - release

    valhalla:
      stage: release
      image: logchange/valhalla:1.15.0
      # without artifacts from other jobs, because valhalla commits all new files
      dependencies: []
      rules:
        - if: $CI_PIPELINE_SOURCE == "merge_request_event" || $CI_PIPELINE_SOURCE == "schedule"
          when: never
        - if: $CI_COMMIT_BRANCH =~ /^release-/ && $CI_COMMIT_TITLE !~ /VALHALLA SKIP/
      script:
        - git switch -C "$CI_COMMIT_BRANCH" # GitLab checks out a commit, valhalla needs a branch
        - valhalla
    ```

    If your pipeline has `workflow: rules`, allow `release-*` branches there as well.

valhalla pushes its own commits to the release branch. The conditions above make sure that they do not start another release. In GitLab they use `[VALHALLA SKIP]`, which valhalla adds to its commit messages.

## 4. Release

Commit these files to the default branch, then:

```bash
git switch -c release-1.0.0
git push origin release-1.0.0
```

Open the pull request that valhalla creates. When the release is ready, you will find a comment there.

After merging, delete the branch. valhalla stops when it finds another `release-*` branch, because two releases at once lead to conflicts.

## Something went wrong?

Read the comments in the pull request first, that is where errors go. Then delete the release branch, and the tag if it was created, fix the problem on the default branch and push the release branch again. The [FAQ](faq.md#troubleshooting) lists common errors.

## What next

- [Hotfix and other kinds of releases](usage.md#release-types)
- [One configuration for many repositories](usage.md#configuration-inheritance)
- [All options](reference.md)
