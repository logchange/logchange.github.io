---
description: Every option of valhalla.yml, predefined variables and environment variables, with differences between GitHub and GitLab.
---

# valhalla Configuration Reference

valhalla reads `valhalla.yml`, or `valhalla-<type>.yml` for [other kinds of releases](usage.md#release-types), from the root of the repository.

## Basic structure

```yaml title="valhalla.yml"
# Optional: start from a shared configuration
extends:
  - https://example.com/valhalla-base.yml

# Required
git_host: github

# Optional: read the version when the branch is named just "release-"
version:
  from_command: "cat version.txt"

# Optional: your own variables
variables:
  IMAGE: "registry.example.com/shop"

# Optional: commands and commit before the release
commit_before_release:
  enabled: True
  username: "release-bot"
  email: "release-bot@example.com"
  msg: "Release {VERSION}"
  before:
    - echo "{VERSION}" > version.txt

# Required
release:
  name: "Release {VERSION}"
  description:
    from_command: "cat release-notes.md"
  milestones: # GitLab
    - "{VERSION}"
  assets:
    files: # GitHub
      - "dist/*.zip"
    links: # GitLab
      - name: Documentation
        url: https://docs.example.com/{VERSION}
        link_type: other

# Optional: name of the tag
tag:
  name: "v{VERSION}"

# Optional: commands and commit after the release
commit_after_release:
  enabled: True
  msg: "Prepare next version"
  before:
    - ./next-version.sh

# Optional: pull request or merge request
merge_request:
  enabled: True
  target_branch: main
  title: "Release {VERSION}"
  description: "Created by the release job"
  reviewers:
    - your-login
  auto_merge: False
```

## `git_host`

Required. Use `github` or `gitlab`. The field documents the intent; at runtime valhalla recognizes the platform by the variables of GitHub Actions or GitLab CI/CD. It does not run outside of them.

## `extends`

A list with one URL of a parent configuration. See [Configuration inheritance](usage.md#configuration-inheritance) for the merging rules. The URL can contain environment variables, for example `{CONFIG_URL}`.

## `version`

| Field | Description |
|-------|-------------|
| `from_command` | Bash command that prints the version. Used only when the branch name or `VALHALLA_RELEASE_CMD` ends right after the prefix, for example `release-`. |

## `variables`

Your own variables, available everywhere as `{NAME}`. Do not put [secrets](usage.md#variable-system) here. Values must be text, so quote numbers: `PORT: "8080"`.

## `commit_before_release` and `commit_after_release`

Both have the same fields. The first one runs before the tag and release are created, the second one after. A missing section is skipped.

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `enabled` | yes | | `False` skips the commands, the commit and the push |
| `msg` | when enabled | | Commit message. valhalla adds `[VALHALLA SKIP]` at the end |
| `before` | when enabled | | List of Bash commands to run before the commit. The first one that fails stops the release |
| `username` | no | `valhalla-bot` | Author name of the commit |
| `email` | no | `valhalla-bot@logchange.dev` | Author email of the commit |

If the commands change nothing, no commit is created.

## `release`

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `description.from_command` | yes | | Bash command whose output becomes the description of the release. If it fails, the description is empty |
| `name` | no | version | Name of the release |
| `milestones` | no | | GitLab only. Titles of existing milestones |
| `assets.files` | no | | GitHub only. Files to upload, wildcards allowed |
| `assets.links` | no | | GitLab only. Links with `name`, `url` and `link_type`, all required |

`link_type` is one of the [GitLab link types](https://docs.gitlab.com/api/releases/links/): `other`, `runbook`, `image`, `package`.

## `tag`

| Field | Default | Description |
|-------|---------|-------------|
| `name` | version | Name of the tag. Use `v{VERSION}` for tags with a prefix |

## `merge_request`

Describes the pull request on GitHub and the merge request on GitLab. It is opened at the start, so you can follow the release in its comments. Since 1.15.0 it is assigned to the person who started the release.

!!! warning "Without this section the request is created anyway"

    valhalla then uses default values. To turn it off, write `enabled: False`.

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `enabled` | yes | | Whether to create the request |
| `target_branch` | no | see below | Branch to merge into |
| `title` | no | `Releasing version {VERSION} with valhalla!` | Title |
| `description` | no | short note about valhalla | Description |
| `reviewers` | no | | List of logins. Unknown ones are reported as a warning, and on GitHub one unknown login means that nobody is asked. On GitHub the author of the request is skipped |
| `auto_merge` | no | `False` | Merge automatically when allowed |

### `target_branch`

On GitLab the default is the default branch of the project. GitHub Actions does not give this information in a variable, so valhalla uses `main`. If your default branch has another name, set `target_branch` or the `GITHUB_DEFAULT_BRANCH` variable.

### `auto_merge`

After a successful release valhalla asks the platform to merge the request as soon as it has the required approvals and the pipeline is green. Available since 1.14.0.

- **GitHub:** turn on "Allow auto-merge" in the repository settings and protect the target branch with required reviews.
- **GitLab:** configure approval rules, otherwise the request is merged right after the pipeline succeeds.

## Predefined variables

| Variable | Description | Example for `release-2.1.3-RC1` |
|----------|-------------|---------------------------------|
| `{VERSION}` | Full version | `2.1.3-RC1` |
| `{VERSION_MAJOR}` | Major number | `2` |
| `{VERSION_MINOR}` | Minor number | `1` |
| `{VERSION_PATCH}` | Patch number | `3` |
| `{VERSION_SLUG}` | Version for URLs and host names, lowercase | `2-1-3-rc1` |
| `{AUTHOR}` | Login of the person who started the release | `jane` |
| `{VALHALLA_TOKEN}` | The access token, masked in valhalla logs | |

They cannot be overridden.

## Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `VALHALLA_TOKEN` | yes | Token used to push, create the release and the request |
| `VALHALLA_RELEASE_CMD` | no | Starts a release [without a release branch](usage.md#from-a-variable-in-gitlab), for example `release-2.1.3` |
| `GITHUB_DEFAULT_BRANCH` | no | Target branch on GitHub when `target_branch` is not set |

Other environment variables can be used in the configuration too, for example `{CI_PIPELINE_ID}` in GitLab or `{GITHUB_RUN_ID}` in GitHub Actions.
