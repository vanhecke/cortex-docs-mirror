---
description: Block vulnerable container images at the Jenkins build stage.
tags:
  - cortex-cloud
  - appsec
---

# Jenkins plugin for CI image scans

The Cortex Cloud plugin for Jenkins blocks vulnerable container images at the build stage, before a vulnerable artifact is pushed to a registry or promoted to a deployment. Add a scan step to a Jenkins job — through the job configuration form in a **Freestyle** job, or through the **Jenkinsfile** in a Pipeline job — and the plugin runs a Cortex Unified CLI image scan against your Cortex Cloud tenant, attaches the findings to the build page, reports the scan to the tenant for review in the Cortex Cloud console, and fails the build when findings breach the severity threshold you set or when the tenant rejects the image.

**Scope**: This guide covers container image scanning in Jenkins. The plugin does not scan source code, does not onboard the Jenkins instance as a data source, and does not replace Application Security Policies —it enforces at the CI stage, after code is merged and before an artifact is promoted.

## Prerequisites

| **Prerequisite**                      | **Detail**                                                                                                                                                 |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Jenkins version                       | Jenkins 2.479.3 or newer                                                                                                                                   |
| Java on the controller                | Java 17 or newer on the Jenkins controller. The build agent does not require Java — the Cortex Unified CLI is a self-contained binary                      |
| Cortex Cloud tenant credentials       | An API base URL, an API key, and the numeric API key ID. Generate the API key in the Cortex Cloud console under **Settings > Configurations > API Keys**   |
| Cloud Workload Protection entitlement | Container image scanning is a Cloud Workload Protection capability. Confirm the Cortex Cloud license carries the entitlement before configuring the plugin |
| Container runtime on the agent        | A Docker daemon reachable from the build agent that runs the scan, so the Cortex Unified CLI can read the image being scanned                              |
| Outbound HTTPS from the agent         | The agent downloads the Cortex Unified CLI from the tenant and uploads scan results over HTTPS                                                             |
| Jenkins permissions                   | Overall/Administer to install the plugin and configure the tenant connection. Job/Configure on a job is sufficient to add the scan step to that job        |
| Cortex API key permissions            | Write permission. The plugin requires the same permissions as a cortexcli image scan run from a terminal                                                   |

IMPORTANT: Grant the API key **write** permission. Write permission allows the Cortex CLI to report scan results to the tenant. Without write permission, the scan runs in no-upload mode and produces no inventory row in the Cortex Cloud console, so the build gates on findings that the tenant never records.

**Note**: To view Jenkins scan results in the Cortex Cloud console, a console user requires the `Application Security CI CD Scans View` permission. This permission governs console visibility only and is not required by the API key that the plugin uses. The AppSec Admin role — or a custom role carrying repository and scan management permissions — is required only to call the public scan management APIs, which the plugin does not call.

### Next steps

* [install-and-configure-the-jenkins-plugin](jenkins-plugin-for-ci-image-scans/install-and-configure-the-jenkins-plugin "mention")
* [review-scan-results](jenkins-plugin-for-ci-image-scans/review-scan-results "mention")
* [references](jenkins-plugin-for-ci-image-scans/references "mention")
* [troubleshooting](jenkins-plugin-for-ci-image-scans/troubleshooting "mention")

<br>
