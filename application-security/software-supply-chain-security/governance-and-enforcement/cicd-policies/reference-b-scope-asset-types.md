---
description: Supported asset types and values for CI/CD policy scope.
tags:
  - cortex-cloud
  - appsec
---

# Reference B: Scope Asset Types

The following asset types and values are supported:

| Asset type                           | Values or input                                                                                                                                                                                                                                                         |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Category**                         | Application, CI/CD Instance, CI/CD Pipeline, VCS Collaborator, VCS Organization. Selecting a category displays its available asset values. The policy applies to every displayed asset unless you add another attribute filter, such as **Business Application Names**. |
| **Business Application Names**       | Enter names in the text field                                                                                                                                                                                                                                           |
| **Application Business Criticality** | Critical, High, Medium, Low                                                                                                                                                                                                                                             |
| **Application Business Owner**       | Enter names in the text field.                                                                                                                                                                                                                                          |
| **CI/CD Instance Name**              | Enter instance names in the text field                                                                                                                                                                                                                                  |
| **CI/CD Instance ID**                | Enter Instance IDs in the text field                                                                                                                                                                                                                                    |
| **CI/CD Pipeline Name**              | Enter pipeline names in the text field                                                                                                                                                                                                                                  |
| **CI/CD Pipeline ID**                | Enter pipeline IDs in the text field                                                                                                                                                                                                                                    |
| **VCS Collaborator Name**            | Enter user names in the text field                                                                                                                                                                                                                                      |
| **VCS Collaborator Email**           | Enter user emails in the text field                                                                                                                                                                                                                                     |
| **VCS Collaborator MFA Enabled**     | Select All, Yes, No                                                                                                                                                                                                                                                     |
| **VCS Collaborator Last Observed**   | The type of user                                                                                                                                                                                                                                                        |
| **VCS Organization Name**            | Enter VCS organization names in the text field.                                                                                                                                                                                                                         |
| **Repository Name**                  | Enter repository names in the text field.                                                                                                                                                                                                                               |
| **Is Public Repository**             | Select All, Yes, No                                                                                                                                                                                                                                                     |
| **Provider**                         | AWS Code Build, AWS Code Commit, Azure Repos, Bitbucket, Bitbucket Data Center, Circle CI, Cortex CLI, GiHub, GitHub Actions, GitLab, GitLab Self-Managed, HCP Terraform Tasks, HCP Terraform Enterprise Run Tasks, Jenkins                                             |

{% hint style="info" %}
SBAC scope-based limitations do not apply to **Asset Types**.
{% endhint %}
