---
title: How to stop merge conflicts in CHANGELOG.md
description: Why CHANGELOG.md conflicts in almost every pull request, how to resolve it today, and how merge=union, Changie, Towncrier, Changesets and logchange compare.
---

# How to stop merge conflicts in CHANGELOG.md

**Keep every change in its own file and generate `CHANGELOG.md` during the release.** Two pull requests then never edit the same line. Tools that work this way are Changie, Towncrier, Changesets and logchange. If you do not want a new tool, `merge=union` in `.gitattributes` removes most conflicts in local merges and in GitLab, but GitHub ignores it in pull requests, and it can put entries in the wrong place.

We make logchange, so read the comparison with that in mind. It also says when another tool fits better.

## Why it happens

Everybody adds a line at the same place: the end of the same list in the "Unreleased" section. Git sees two different changes to one place and asks a person to choose, although both lines should stay.

There is also a quieter problem. If a version is released while your pull request is open, your entry can end up under a version that does not contain your change, without any conflict.

## Resolve the conflict you have now

1. Keep the lines from both sides and delete the `<<<<<<<`, `=======` and `>>>>>>>` markers.
2. Check that your entry is still under "Unreleased", not under a version released in the meantime.
3. Remove duplicates, then commit.

The next pull request will conflict again, so choose one of the ways below.

## Ways to prevent it

| Way | Conflicts | What it costs |
|-----|-----------|---------------|
| `CHANGELOG.md merge=union` in `.gitattributes` | mostly gone in local merges and in [GitLab 17.2 or newer](https://gitlab.com/gitlab-org/gitaly/-/merge_requests/7066), still there on GitHub, which [does not support it in pull requests](https://github.com/orgs/community/discussions/9288) | Git keeps the lines of both sides, but not always in the right order or section. The [Git documentation](https://git-scm.com/docs/gitattributes) tells you to verify the result |
| Notes generated from commits | gone | your readers get commit messages, so the commits have to be written for them |
| One file per change | gone | one small file in each pull request and a command in the release |

GitLab had the same problem and [moved to one YAML file per change](https://about.gitlab.com/blog/solving-gitlabs-changelog-conflict-crisis/). Today it can also [generate a changelog from commit titles and trailers](https://docs.gitlab.com/user/project/changelogs/).

## Tools with one file per change

| Tool | You write | Runs as | Choose it when |
|------|-----------|---------|----------------|
| [Changie](https://changie.dev) | YAML | one binary, any language | the tool should work out the next version from the kinds of changes |
| [Towncrier](https://towncrier.readthedocs.io) | text or Markdown, the type is in the file name | Python package, any language | you already have Python in the project |
| [Changesets](https://github.com/changesets/changesets) | Markdown with package names and version bumps | npm package | you publish npm packages, especially from a monorepo |
| [logchange](../tools/logchange/index.md) | YAML with fields for issues, upgrade notes and configuration changes | one binary or Docker image for any language, Maven and Gradle plugins | people who install your software read the changelog, or you build with Maven or Gradle |

All four solve the conflicts. Choose the one that fits your build and your readers.

## Set it up with logchange

[Install it](../tools/logchange/getting-started.md#install) with Homebrew, Docker or as a single binary, then run in your repository:

```bash
logchange init
logchange generate
```

Your existing `CHANGELOG.md` is safe. It moves to `changelog/archive.md`, and `generate` adds it at the end of the new file.

If it has an "Unreleased" section, move those changes to YAML files, as below, delete the section from `changelog/archive.md` and run `logchange generate` again. Otherwise they stay in the archive and are missing from the next release. Commit the result.

From now on every pull request adds one file and does not touch `CHANGELOG.md`:

```yaml title="changelog/unreleased/oauth-login.yml"
title: Sign in with Google and GitHub
type: added
merge_requests:
  - 128
important_notes:
  - Set OAUTH_CLIENT_ID before upgrading
```

On release day one command builds the changelog and the release notes:

```bash
logchange release --versionToRelease 1.4.0
```

An entry from a pull request that is still open stays in `changelog/unreleased/`, so it goes to the next version, where it belongs.

## Questions

### What do I do with pull requests that are already open?

Merge the main branch into them, take `CHANGELOG.md` from the main branch and move the new entry to a file in `changelog/unreleased/`.

### How do I make sure that nobody edits CHANGELOG.md by hand?

Add a CI job that fails when a pull request changes `CHANGELOG.md`, except for the release. Kroxylicious has [such a workflow](https://github.com/kroxylicious/kroxylicious/blob/main/.github/workflows/check-changelog.yaml) for GitHub Actions.

`logchange lint` is a different check. It fails when an entry in `changelog/unreleased/` is broken.

### Does it work for a large project?

[Apache Solr](https://github.com/apache/solr/blob/main/dev-docs/changelog.adoc) replaced its single `CHANGES.txt` with logchange entries. Version 10.0.0 has [267 of them](https://github.com/apache/solr/tree/main/changelog/v10.0.0).

### Can two people still get a conflict?

Only if they give their files the same name. Use the number of the issue or the name of the branch.
