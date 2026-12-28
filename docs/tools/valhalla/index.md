---
title: valhalla, releases on GitHub and GitLab by pushing a branch
description: Release software by pushing a branch. valhalla updates files, creates the tag and release and opens the pull request on GitHub and GitLab.
---

# 🌌 valhalla

**Push a branch, get a release. The checklist that only one person remembers becomes a file in your repository.**

<p>
  <a href="https://github.com/logchange/valhalla"><img src="https://img.shields.io/github/stars/logchange/valhalla" alt="GitHub stars"/></a>
  <a href="https://github.com/logchange/valhalla/releases"><img src="https://img.shields.io/github/v/release/logchange/valhalla" alt="Latest release"/></a>
  <a href="https://hub.docker.com/r/logchange/valhalla"><img src="https://img.shields.io/docker/pulls/logchange/valhalla" alt="Docker pulls"/></a>
</p>

[Set up your first release](getting-started.md){ .md-button .md-button--primary }
[Combine it with logchange](../../together.md){ .md-button }

## What it takes off your list

<div class="grid" markdown>

```text title="By hand"
[ ] set the version in the project
[ ] update the changelog
[ ] commit and push
[ ] create the tag
[ ] create the release, paste the notes
[ ] set the next development version
[ ] commit and push again
[ ] open a pull request to main
[ ] ask for a review
```

```bash title="With valhalla"
git switch -c release-1.4.0
git push origin release-1.4.0
```

</div>

The steps are described once, in `valhalla.yml`:

```yaml title="valhalla.yml"
git_host: github

commit_before_release:
  enabled: True
  msg: "Release {VERSION}"
  before:
    - npm version {VERSION} --no-git-tag-version

release:
  description:
    from_command: "cat release-notes.md"

merge_request:
  enabled: True
  title: "Release {VERSION}"
  reviewers:
    - your-login
```

## What happens after the push

```mermaid
flowchart LR
  A["Read version<br>from the branch"] --> B["Open the<br>pull request"]
  B --> C["Run your commands<br>and commit"]
  C --> D["Create tag<br>and release"]
  D --> E["Prepare the<br>next version"]
  E --> F["Comment:<br>release ready"]
```

Warnings and errors are added as comments to the pull request. When a command fails, the comment links to the job log.

## What you get

- **Anyone can release.** The knowledge is in the repository, not in one person's head.
- **Every release looks the same.** The same steps run in the same order, also on Friday.
- **Different kinds of releases.** Put a hotfix process in `valhalla-hotfix.yml` and start it with `release-hotfix-1.4.1`.
- **One configuration for many repositories.** Keep the common part in one place and use [`extends`](usage.md#configuration-inheritance).
- **Your commands, your stack.** Anything that runs in Bash can be a release step.
- **It can finish the job.** With [auto-merge](reference.md#auto_merge) the pull request is merged when it has approvals and a green pipeline.

## Where it works

| Platform | Release and tag | Pull or merge request | Release assets |
|----------|-----------------|-----------------------|----------------|
| **GitHub**, also Enterprise Server | ✅ | ✅ | uploaded files |
| **GitLab**, also self-managed | ✅ | ✅ | links |

It runs as a job in GitHub Actions or GitLab CI/CD, from the `logchange/valhalla` image. There is no server to maintain.

For Maven in GitLab there is a [complete setup to copy](../../guides/gitlab-release-from-branch.md), with a comparison of other release tools.

## See it in a real project

logchange is released with valhalla on GitHub: [configuration](https://github.com/logchange/logchange/blob/main/valhalla.yml), [workflow](https://github.com/logchange/logchange/blob/main/.github/workflows/valhalla.yml), [releases](https://github.com/logchange/logchange/releases). There is also an [example for GitLab with pnpm](https://github.com/logchange/valhalla/blob/master/examples/valhalla-gitlab-pnpm-logchange.yml).

## Next step

[Getting Started](getting-started.md) has the files to copy. Then see the [Usage Guide](usage.md), the [Reference](reference.md) and the [FAQ](faq.md). Questions and ideas: [GitHub Issues](https://github.com/logchange/valhalla/issues).
