---
description: Review available filters for each Code-to-Cloud dashboard view.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Reference C: Dashboard filters by view

This appendix lists the supported filters per dashboard view. Default filters appear pinned to the dashboard header on first load; non-default filters are available from the **Add filter** picker. ENUM filters with no values in the live data set are dropped from the response, and filters spanning more than one lineage hop are deferred in this release.

## Code-2-Cloud artifact filters

| Filter                             | Field name                          | Default? |
| ---------------------------------- | ----------------------------------- | -------- |
| VCS Organization name              | `xdm__repository__organization`     | Default  |
| VCS Provider                       | `provider`                          | Default  |
| Application Name                   | `business_application_names`        | Default  |
| Include not-onboarded repositories | Toggle                              | Default  |
| Last Commit Time                   | `xdm__repository__last_commit_time` | Optional |
| Cloud Provider                     | `xdm__cloud__provider`              | Optional |

## Code-2-Cloud infrastructure filters

| Filter                 | Field name                      | Default? |
| ---------------------- | ------------------------------- | -------- |
| VCS Provider           | `xdm__asset__provider`          | Default  |
| IaC Resource Framework | `xdm__code__iac__framework`     | Default  |
| Application Name       | `business_application_names`    | Default  |
| Cloud Provider         | `xdm__cloud__provider`          | Default  |
| IaC Resource Type      | `xdm__code__iac__resource_type` | Optional |
| VCS Organization name  | `xdm__repository__organization` | Optional |

## Cloud-2-Code artifact filters

| Filter                          | Field name                         | Default? |
| ------------------------------- | ---------------------------------- | -------- |
| Artifact type                   | `xdm__asset__type__name`           | Default  |
| Cloud Provider                  | `xdm__cloud__provider`             | Default  |
| Application Name                | `xdm__business_application__names` | Default  |
| Container Image Repository Name | `xdm__repository__name`            | Optional |

## Cloud-2-Code infrastructure filters

| Filter                 | Field name                         | Default? |
| ---------------------- | ---------------------------------- | -------- |
| Application Name       | `xdm__business_application__names` | Default  |
| Cloud Provider         | `xdm__asset__provider`             | Default  |
| IaC Resource Framework | `xdm__code__iac__framework`        | Default  |
| IaC Resource Type      | `xdm__code__iac__resource_type`    | Optional |
| Cloud asset type       | `xdm__cloud__asset__type`          | Optional |
