---
description: >-
  Reference details for Application Criteria types, evaluation, business
  context, and application scope.
tags:
  - cortex-cloud
  - appsec
---

# Reference: Core concepts

## Criteria types

Cortex Cloud supports two Criteria types, targeting different asset domains. Select the type that matches the source of organizational truth for your applications.

| Type      | Asset domain     | Grouping mechanism                                                                                                                                                                                 | Use when                                                                                                                                                                                                                |
| --------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code**  | VCS repositories | Groups assets by VCS hierarchy (organization, project, or repository). A single code Criteria can target multiple VCS provider types in the same rule (for example, GitHub, GitLab, and Bitbucket) | Grouping code repositories and their connected runtime/deployment assets into applications based on VCS structure. This is the most common Criteria type for organizations with code-centric ownership models           |
| **Cloud** | Cloud resources  | Groups assets by shared cloud resource tag key-value combinations within a single cloud provider. By default, matching assets in different accounts of the provider become one application         | Grouping cloud resources (compute instances, serverless functions, storage) into applications based on existing tagging conventions. Use this when the cloud tag model is the source of truth for application ownership |

## Code-to-Cloud unification

You do not have to choose between code and cloud Criteria; both operate concurrently. When a Code rule groups a source repository and a Cloud rule groups the live infrastructure running that code, the platform automatically merges them into a single application boundary to provide true end-to-end risk correlation.

## Continuous evaluation logic

The Criteria engine operates on a continuous evaluation model. It evaluates rules immediately upon saving and re-evaluates them on a periodic background cadence. As repositories are added, renamed, or removed, and as cloud resources gain or lose tags, the engine automatically updates application membership without manual intervention.

### Preview evaluation

The **Review & Confirm** step evaluates the Criteria before you save it and lists the applications it will create. The preview uses current asset data and counts only the assets in your access scope.

The preview leaves out Code-to-Cloud enrichment so that it can return quickly. Created applications can therefore contain more assets than the preview showed. Each preview row lists at most five sample entries, and the total appears as a separate estimated count.

A created application that differs from the preview in name or grouping is not explained by enrichment, and you should investigate it.

### Application limit

Each tenant has a maximum number of business applications. The default is 5,000. To raise it, contact support.

| State                  | Behavior                                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| Within limit           | Current applications plus new applications stay at or below the limit. You can create the Criteria.         |
| Would exceed the limit | The new applications would push the total past the limit. You cannot create the Criteria. Narrow its scope. |
| Limit reached          | You cannot start a new Criteria.                                                                            |

The limit also applies when existing Criteria refresh. If a refresh would exceed the limit, Cortex Cloud creates the applications that fit, in alphabetical order by name, skips the rest, and shows a warning. Assets in skipped applications belong to no application and contribute no business criticality to Urgency.

## How business context prioritizes risk

When you define a Criteria rule, you assign business tags that every generated application automatically inherits. The platform uses these tags to prioritize issues.

**Business criticality** directly influences **Urgency** calculations. High business criticality elevates the Urgency tier of every issue associated with the application.

**Business owner** determines who receives notifications and owns issue remediation.

## Application access and policy scope

Criteria-generated applications define the scope for security controls. The platform uses these boundaries to enforce Unified Application Security Policies and Scope-Based Access Control (SBAC).

**SBAC** scopes user access to specific application boundaries. **Policies** scope security enforcement to application boundaries. Refer to [scope-user-access-to-applications-application-sbac](../scope-user-access-to-applications-application-sbac "mention") for more information.
