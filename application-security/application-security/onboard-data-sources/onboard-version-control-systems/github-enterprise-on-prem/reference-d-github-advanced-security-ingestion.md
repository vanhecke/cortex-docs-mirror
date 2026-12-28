---
description: Bring GitHub Advanced Security alerts into Cortex Cloud.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: GitHub Advanced Security ingestion

The optional **Advanced Security** step brings alerts that GitHub Advanced Security (GHAS) already produced into Cortex Cloud, so they appear alongside Cortex findings. It is available for all three GitHub SaaS ownership models.

### What is ingested

No other GHAS features are ingested. Secret scanning alerts, for example, are not ingested.

### Prerequisites

* Dependabot alerts or code scanning must be enabled for the repositories in GitHub
* No additional OAuth scope is requested. Cortex Cloud reads the alerts with the existing `repo` scope. For details, refer to [reference-a-github-enterprise-oauth-scopes](reference-a-github-enterprise-oauth-scopes "mention")

### Options

| Option                                         | Behavior                                                                                                           |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Enable GitHub Advanced Security ingestion**  | Off by default. Leave it off to skip GHAS ingestion                                                                |
| **Dependabot (SCA)**, **Code scanning (SAST)** | Select at least one. Both are selected the first time you turn ingestion on                                        |
| **All repositories** (default)                 | Every repository selected in the previous step, including repositories added to that selection later               |
| **Specific repositories**                      | A subset of the repositories selected in the previous step. A repository outside that selection cannot be included |

If GitHub returns **access** **denied** for a repository (GHAS not enabled, or permission missing), Cortex Cloud ingests no GHAS data findings and does not retry.

### Change the configuration later

Open the integration with **Edit instance** and go to the **Advanced Security** step. If repositories you selected earlier are no longer in the repository selection, Cortex Cloud removes them and shows a notice.
