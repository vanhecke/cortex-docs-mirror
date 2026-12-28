---
description: >-
  Group assets into applications automatically with rules based on VCS hierarchy
  or cloud tags.
tags:
  - cortex-cloud
  - appsec
---

# Define business applications by code or cloud criteria

Criteria serve as the authoritative logic for application grouping. They use rules based on Version Control System (VCS) hierarchies—like organizations, projects, or repositories—and cloud resource tags to dynamically create and maintain your asset inventory.

## Prerequisites

Before creating criteria in Cortex Cloud Application Security, verify the following requirements.

| Requirement                        | Description                                                                                                                       |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| License                            | An active base Cortex Cloud license (Posture or Runtime) with the Application Security module add-on enabled                      |
| RBAC role                          | The AppSec Admin role or a custom role with `read/write` access to application resources in the ASPM module                       |
| VCS integration (Code criteria)    | At least one Version Control System (GitHub, GitLab, Bitbucket, Azure DevOps) integrated and active with onboarded repositories   |
| Cloud integration (Cloud criteria) | At least one cloud account (AWS, GCP, Azure) integrated and active with discovered cloud resources                                |
| SBAC scope (Code criteria)         | VCS organizations, projects, and repositories must belong to your SBAC Asset Groups. The preview counts only assets in your scope |
| Application capacity               | The tenant must be below its application limit (default 5,000). When the limit is reached, you cannot start a new Criteria.       |
| API key (optional)                 | A valid Cortex Cloud API key with ASPM read/write permissions. Required only for programmatic Criteria management                 |

## Creation methods

You can build Criteria-based applications using one of these methods:

* **Application Criteria**: Automatically create and maintain applications in bulk. Define rules using either code attributes or cloud tags.
  * **Code Criteria**: Group applications by VCS hierarchy. Refer to [define-applications-by-code-criteria](defining-business-applications/define-applications-by-code-criteria "mention")
  * **Cloud Criteria**: Group applications by cloud resource tags. Refer to [define-applications-by-cloud-criteria](defining-business-applications/define-applications-by-cloud-criteria "mention")
* **Public API**: Automate application provisioning and synchronize your business context by defining applications programmatically. For more information, refer to [manage-criteria-via-the-public-api](defining-business-applications/manage-criteria-via-the-public-api "mention")

### Criteria management capabilities

You can manage application criteria through the Cortex Cloud tenant (UI) or programmatically via the Cortex Cloud Public API.

| Capability                     | Tenant (UI) | API |
| ------------------------------ | ----------- | --- |
| Create Criteria                | ✓           | ✓   |
| Preview generated applications | ✓           | ✗   |
| Edit Criteria                  | ✗           | ✗   |
| Delete Criteria                | ✓           | ✓   |
| Manual Refresh                 | ✗           | ✗   |
| List Criteria                  | ✓           | ✓   |
| View Criteria details          | ✓           | ✓   |
| View generated applications    | ✓           | ✓   |

## Core achievements

* **Automated application provisioning**: Creating a single criteria definition generates multiple applications automatically, eliminating the need to create each application individually through the console
* **Dynamic asset grouping**: When **Auto-refresh related app assets** is enabled (the default), Cortex Cloud re-evaluates each application every four hours. As new repositories are onboarded or cloud resources are provisioned, matching assets are automatically added to the appropriate applications. Assets that no longer match are automatically removed
* **Consistent business context**: Criteria enforce uniform business metadata (ownership, criticality) across all generated applications, preventing inconsistent manual configurations
* **Scalable application management**: Organizations with hundreds of repositories or cloud accounts can manage application definitions through a small number of criteria rules rather than maintaining individual application configurations

## Core concepts

* **Criteria types**: Use code Criteria for VCS repositories or cloud Criteria for tagged cloud resources
* **Code-to-Cloud unification**: Code and cloud Criteria can merge related assets into one application
* **Continuous evaluation**: Criteria update application membership as assets and tags change, while **Auto-refresh related app assets** is enabled. See [#auto-refresh-related-app-assets](../../../settings/application-security-settings/application-settings#auto-refresh-related-app-assets "mention")
* **Business context**: Inherited criticality and ownership determine issue priority and accountability
* **Access and policy scope**: Applications define boundaries for SBAC and security policies

For detailed definitions and behavior, see [reference-core-concepts](defining-business-applications/reference-core-concepts "mention").

## View and manage Criteria

Manage existing Criteria in the criteria inventory table. For tenant (UI) instructions, see [Manage Criteria via the tenant (UI)](defining-business-applications/view-and-manage-criteria-via-the-tenant-ui).

For programmatic management, see [the Criteria API](defining-business-applications/manage-criteria-via-the-public-api).
