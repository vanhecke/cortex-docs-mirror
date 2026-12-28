---
description: >-
  Control which scanners run on each repository and how pull request scans
  behave.
tags:
  - cortex-cloud
  - appsec
---

# Scan settings

**Scan** configuration decides which scanners run on each repository and how pull request scans behave. Each repository is set to one of two modes:

* **Global**: The repository follows the tenant baseline on Global Scan Configuration. Every change to the baseline reaches it. See [global-scan-configurations](scan-settings/global-scan-configurations "mention")
* **Custom**: The repository keeps its own settings. Later changes to the baseline do not reach it. See [custom-scan-configurations](scan-settings/custom-scan-configurations "mention")
