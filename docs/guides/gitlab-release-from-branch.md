---
title: Release a Maven project in GitLab by pushing a branch
description: Push release-1.4.0 and let GitLab CI set the version, write the changelog, create the tag, the release and the merge request. A setup to copy.
---

# Release a Maven project in GitLab by pushing a branch

**Push a branch named `release-1.4.0`, and one GitLab CI job sets the version in `pom.xml`, writes the changelog, creates the tag and the GitLab release, sets the next `-SNAPSHOT` version and opens the merge request.** The job runs [valhalla](../tools/valhalla/index.md). You need two files and one access token.

```bash
git switch -c release-1.4.0
git push origin release-1.4.0
```

We make valhalla. [Other tools](#is-there-another-tool-for-this) fit better if you want the version to be worked out from commits.

## 1. Create an access token

Create a [project access token](https://docs.gitlab.com/user/project/settings/project_access_tokens/) with the `api` and `write_repository` scopes and a role that can push to `release-*` branches. On the free plan of GitLab.com project tokens are not available, use a personal access token there. Save it in **Settings > CI/CD > Variables** as `VALHALLA_TOKEN` and mark it as masked. If you protect the variable, protect the `release-*` branches too, otherwise the job will not see it.

`CI_JOB_TOKEN` is not enough.

## 2. Describe the release

```yaml title="valhalla.yml"
git_host: gitlab

commit_before_release:
  enabled: True
  msg: "Release {VERSION}"
  before:
    - mvn versions:set -DnewVersion={VERSION} -DgenerateBackupPoms=false
    - logchange release --versionToRelease {VERSION}

release:
  description:
    from_command: "cat changelog/v{VERSION}/version-summary.md"

commit_after_release:
  enabled: True
  msg: "Prepare the next version"
  before:
    - mvn build-helper:parse-version versions:set -DnewVersion=\${parsedVersion.majorVersion}.\${parsedVersion.nextMinorVersion}.0-SNAPSHOT -DgenerateBackupPoms=false

merge_request:
  enabled: True
  title: "Release {VERSION}"
```

The version comes from the name of the branch. After `1.4.0` the project gets `1.5.0-SNAPSHOT`. If your parent POM is in a private repository, Maven needs access to it in this job too.

The changelog is written by [logchange](../tools/logchange/getting-started.md), which is already in the image. Run `logchange init` in the repository once before the first release. If you do not keep a changelog, delete the `logchange` line and put another command in `from_command`, for example `echo 'Release {VERSION}'`.

## 3. Add the job

```yaml title=".gitlab-ci.yml"
stages:
  - release

valhalla:
  stage: release
  image: logchange/valhalla:1.15.1
  # without artifacts from other jobs, because valhalla commits all new files
  dependencies: []
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event" || $CI_PIPELINE_SOURCE == "schedule"
      when: never
    - if: $CI_COMMIT_BRANCH =~ /^release-/ && $CI_COMMIT_TITLE !~ /VALHALLA SKIP/
  script:
    - valhalla
```

valhalla adds `[VALHALLA SKIP]` to its commits, so they do not start another release. If your pipeline has `workflow: rules`, allow `release-*` branches and tags there as well.

Commit both files to the default branch.

## 4. Publish the artifact

valhalla does not build or deploy your application. Do it in the pipeline of the tag, with the image and the JDK you use every day:

```yaml title=".gitlab-ci.yml"
deploy:
  stage: release
  image: maven:3-eclipse-temurin-21
  rules:
    - if: $CI_COMMIT_TAG
  script:
    - mvn deploy -s ci_settings.xml
```

It needs `distributionManagement` in `pom.xml` and credentials in `ci_settings.xml`. GitLab describes both for its own [Maven registry](https://docs.gitlab.com/user/packages/maven_repository/).

## 5. Release

Push the branch and open the merge request that appears. A comment says when the release is ready. Merge it before the next release and make sure that the branch is deleted, because valhalla stops when another `release-*` branch exists. If nothing happens after the next push, see the [FAQ](../tools/valhalla/faq.md#nothing-starts-after-i-push-the-release-branch).

Try it on a test repository first. There is no dry run: every run creates a real tag and a real release.

## Is there another tool for this?

| Tool | Choose it when |
|------|----------------|
| [semantic-release](https://semantic-release.org) | the version should follow from commit messages, without a release branch |
| [releaser-pleaser](https://github.com/apricote/releaser-pleaser) | you want a merge request that is always ready, and merging it makes the release |
| [maven-release-plugin](https://maven.apache.org/maven-release/maven-release-plugin/) | versions, a tag and a deployment are enough, without a GitLab release and a merge request |
| [JReleaser](https://jreleaser.org) | the version is already set and you want to publish to many places |
| [valhalla](../tools/valhalla/index.md) | a person decides about the version and pushes a branch, and the same process should work in many repositories, also for hotfixes |

## Questions

### Does it work for a project without Maven?

Yes. Replace the `mvn` lines with your own commands, for example `npm version {VERSION} --no-git-tag-version`. See [recipes](../tools/valhalla/usage.md#recipes).

### Does it work on GitHub?

Yes, set `git_host: github` and use the [workflow for GitHub Actions](../tools/valhalla/getting-started.md#3-add-the-ci-job).

### How do I release a hotfix?

Describe it in `valhalla-hotfix.yml` and push `release-hotfix-1.4.1`. See [release types](../tools/valhalla/usage.md#release-types).

### How do I use one configuration in many repositories?

Keep the common part in one file and point to it with [`extends`](../tools/valhalla/usage.md#configuration-inheritance).
