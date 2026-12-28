---
description: Asset types each policy type can be scoped to.
tags:
  - cortex-cloud
  - appsec
---

# Reference C: Scope mapping details

The following table documents the implicit constraints that the Policy Type imposes on the scope step. The wizard automatically loads the correct table based on your initial selection to ensure users cannot scope policies to incompatible asset types

<table data-header-hidden><thead><tr><th width="252"></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Policy type</strong></td><td><strong>Scope table</strong></td><td><strong>Scopes to</strong></td></tr><tr><td><strong>Code scanners</strong></td><td>APPLICATION_POLICIES_SCOPE</td><td>Code repositories and container images (image registries) Use this for vulnerabilities, secrets, SAST, and license compliance across the artifact lifecycle</td></tr><tr><td><strong>CI/CD Configuration scanners</strong></td><td>APPLICATION_POLICIES_CICD_ONLY_SCOPE</td><td>CI/CD pipeline configurations and CI instances Use this to govern the security posture of the build infrastructure itself</td></tr><tr><td><strong>Drift Detection scanner</strong></td><td>APPLICATION_POLICIES_SCOPE_WITH_CLOUD_ASSETS</td><td>Cloud assets and their associated IaC definitions Use this to identify discrepancies between your Terraform/CloudFormation code and live production environments</td></tr></tbody></table>

**RBAC vs. SBAC Logic**

* **RBAC (Role-Based Access Control):** Controls actions (such as who is allowed to create, edit, or delete a policy)
* **SBAC (Scope-Based Access Control):** Controls data (which assets the policy evaluates and which issues the user is permitted to see)
