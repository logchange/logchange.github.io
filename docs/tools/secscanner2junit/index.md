---
title: SecScanner2JUnit
description: Show GitLab SAST, secret detection and container scanning results in merge requests on the free tier by converting them to JUnit reports.
---

# 🛡️ SecScanner2JUnit

**See security findings in the GitLab merge request, without the Ultimate tier.**

<p>
  <a href="https://github.com/logchange/SecScanner2JUnit"><img src="https://img.shields.io/github/stars/logchange/SecScanner2JUnit" alt="GitHub stars"/></a>
  <a href="https://pypi.org/project/secscanner2junit/"><img src="https://img.shields.io/pypi/v/secscanner2junit" alt="PyPI version"/></a>
  <a href="https://hub.docker.com/r/logchange/secscanner2junit"><img src="https://img.shields.io/docker/pulls/logchange/secscanner2junit" alt="Docker pulls"/></a>
</p>

GitLab lets you run SAST, secret detection and container scanning on every tier, but shows the results in merge requests only on Ultimate. On the free tier they end up in a JSON file that nobody downloads. Test results, on the other hand, are shown to everyone. SecScanner2JUnit converts the first into the second.

## Try it

This job shows leaked secrets in the merge request:

```yaml title=".gitlab-ci.yml"
stages:
  - test
  - convert

include:
  - template: Security/Secret-Detection.gitlab-ci.yml

secret_detection:
  artifacts:
    paths:
      - gl-secret-detection-report.json
    when: always

secret_convert:
  stage: convert
  image:
    name: logchange/secscanner2junit:latest
    entrypoint: [""]
  dependencies:
    - secret_detection
  script:
    - ss2ju secrets gl-secret-detection-report.json gl-secret-detection-report.xml
  artifacts:
    reports:
      junit: gl-secret-detection-report.xml
```

Without Docker, install it with `pip3 install SecScanner2JUnit`. It needs Python 3.10 or newer.

## Supported reports

| Report | Command |
|--------|---------|
| Secret detection | `ss2ju secrets <input.json> <output.xml>` |
| SAST, including infrastructure as code | `ss2ju sast <input.json> <output.xml>` |
| Container scanning | `ss2ju container_scanning <input.json> <output.xml>` |
| [OWASP Dependency-Check](https://github.com/dependency-check/DependencyCheck) for Maven | `ss2ju maven_dependency_check <input.json> <output.xml>` |

## Ignore known findings

List the findings you have accepted in a file and pass it as the last argument:

```yaml title=".gitlab/ss2ju-config.yml"
sast:
  suppressions:
    - type: "cwe"
      value: "2555"
    - type: "find_sec_bugs_type"
      value: "SPRING_ENDPOINT"
    - id: "db914ce5737b49650ae650fc3b0fe38a531eadd8ea780f48a013419c4adec7f0"
```

```bash
ss2ju sast gl-sast-report.json gl-sast-report.xml .gitlab/ss2ju-config.yml
```

More examples, also for SAST with several scanners, are in the [project README](https://github.com/logchange/SecScanner2JUnit#readme). If you have GitLab Ultimate, use its built-in reports instead.
