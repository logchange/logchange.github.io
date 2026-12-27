---
description: Answers to common questions about valhalla and solutions to the errors you may see during a release.
---

# valhalla FAQ

## General

### Which platforms are supported?

GitHub and GitLab, both in the cloud and self-hosted. On GitHub valhalla creates releases since version 1.9.2.

### Do I have to use logchange?

No. The release description comes from any command you choose. logchange is one good source of it, and its CLI is already in the image. See [Use them together](../../together.md).

### How is it different from a release script in CI?

You can write one, and many teams do. Then it has to be copied to every repository, it has to talk to the platform's API, avoid starting itself in a loop and tell people what failed. valhalla does these things, and your commands stay in one readable file.

### Can I test it without making a release?

There is no dry-run mode. Use a separate test repository, because every run creates a real tag and release.

### Can I run it on my computer?

No. valhalla needs the environment of GitHub Actions or GitLab CI/CD and stops with `Could not detect git host!` outside of it.

## Setup

### What permissions does the token need?

- **GitHub:** write access to contents and pull requests, and to workflows if your release branches change files in `.github/workflows/`.
- **GitLab:** the `api` and `write_repository` scopes. `CI_JOB_TOKEN` is not enough.

### Why do my workflows not start after the release on GitHub?

GitHub [does not start workflows](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow) for tags and releases created with the built-in `GITHUB_TOKEN`. Use a personal access token or a GitHub App token as `VALHALLA_TOKEN`.

### Why is `dependencies: []` in the GitLab job?

valhalla commits all new files that are not ignored. Without this line GitLab would download artifacts from earlier jobs, and they could end up in the commit.

### How do I release several components from one repository?

Create a file per component, for example `valhalla-frontend.yml` and `valhalla-backend.yml`, and push `release-frontend-1.2.3` or `release-backend-2.1.0`. Release them one at a time.

### Can I turn off some steps?

Yes, set `enabled: False` in `commit_before_release`, `commit_after_release` or `merge_request`. The release itself is always created.

## Troubleshooting

### Nothing starts after I push the release branch

- **GitHub:** the workflow runs only when the push creates the branch. If the branch already exists, delete it and push again. The workflow file has to be on the release branch, so merge it to the default branch first.
- **GitLab:** the job skips a commit with `VALHALLA SKIP` in the title. After a fast-forward merge of the previous release this can be the last commit of the default branch. Add any commit, or merge with a merge commit or squash.

### The comment says "successful", but there is no release on GitHub

valhalla reports a failed creation of a GitHub release only as a warning in an earlier comment. The usual reasons are:

- a release for this tag already exists
- the release branch changes files in `.github/workflows/`, and the token has no permission to write workflows

If only the tag exists, GitHub creates the release, but from the old commit of that tag. Delete the tag before you repeat a release.

### The release has an empty description

The command in `release.description.from_command` failed, for example because the file does not exist. Check the job log.

### Cannot have more than one release in progress at the same time

There is another branch that starts with `release-`. Merge or close the previous release and delete its branch. valhalla checks this since 1.11.0.

### This is not a release branch

The job was started on a branch without the `release-` prefix, and `VALHALLA_RELEASE_CMD` is not set. Check the conditions of the CI job.

### Version to release is empty

The branch is named just `release-`, but `version.from_command` is missing, fails or prints nothing. Add the version to the branch name or fix the command.

### Executing command ... finished with code

One of your commands failed. The comment shows it as it is written in `valhalla.yml`, with a link to the job log, where you can find its output.

If the command comes from `release.description`, the release was not stopped, see [The release has an empty description](#the-release-has-an-empty-description). In other cases it was stopped. To try again:

1. Delete the release branch, and the tag if it was created.
2. Fix the problem on the default branch.
3. Push the release branch again.

### Failed to push to remote

The token cannot push to the release branch. Check its permissions and the protection rules for `release-*` branches.

### HEAD is a detached symbolic reference

GitLab checks out a commit instead of a branch, and valhalla older than 1.15.1 cannot push then. Use a newer image.

### detected dubious ownership in repository

Git refuses to work in a directory that belongs to another user, which is common in GitHub Actions containers. Run this before `valhalla`:

```bash
git config --global --add safe.directory "$PWD"
```

### Too many files are committed

Add build output to `.gitignore`. For Maven projects add `.m2/` and use `-DgenerateBackupPoms=false` with `versions:set`.

### Releases start in a loop

The CI job must not run for commits made by valhalla. Compare your conditions with [Getting Started](getting-started.md#3-add-the-ci-job).

### `mvn logchange:release` fails with an unsupported class version

The image runs Maven on Java 8, and the logchange Maven plugin needs Java 17. Use `logchange release --versionToRelease {VERSION}`, the CLI does not need Java.

---

Did not find an answer? [Open an issue](https://github.com/logchange/valhalla/issues).
