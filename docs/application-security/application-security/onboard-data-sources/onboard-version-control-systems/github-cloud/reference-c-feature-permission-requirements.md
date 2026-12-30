# Reference C: Feature permission requirements

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > GitHub SaaS > Reference C: Feature permission requirements
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/github-cloud/reference-c-feature-permission-requirements
Products: cortex-cloud, appsec
Summary: Permissions each feature group requires from a Customer Owned GitHub App.
This reference lists the three feature groups that Cortex Cloud evaluates against a Customer Owned GitHub App permissions, and the permission each feature group requires. When a Customer Owned GitHub App is missing a listed permission, or holds a permission at a level lower than required, Cortex Cloud raises a warning for that feature group on the integration status — refer to Refer to [#update-customer-owned-github-app-permissions-or-resolve-integration-errors](post-onboarding-management-and-verification.md). A `write` permission satisfies a requirement for `read` or `write`; a `read` permission satisfies only a `read` requirement.

| Feature group | Required permissions | Impact when missing or insufficient |
| --- | --- | --- |
| **Periodic Scans** | `contents: read`, `metadata: read` | Repository code cannot be read and periodic scans fail |
| **PR Scans** | `contents: read`, `pull_requests: read` | Pull request code changes cannot be read and pull request scans fail |
| **Automatic Fix PRs** | `contents: write`, `pull_requests: write` | Automatic fix pull requests cannot be created. This is the same permission gate applied to the **Open Fix Pull Request** action |

NOTE: The feature permission requirements apply only to Customer Owned GitHub App integrations. The shared Cortex GitHub App holds the required permissions and is not evaluated against these feature groups.
