# GitHub SaaS

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > GitHub SaaS
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/github-cloud
Products: cortex-cloud, appsec
Summary: Scan GitHub SaaS repositories for secrets, IaC misconfigurations, vulnerabilities, and license issues.
Integrate Cortex Cloud Application Security with your GitHub SaaS version control system (VCS) to enable security scans for exposed secrets, infrastructure-as-code (IaC) misconfigurations, vulnerabilities, package operational risks, and license compliance issues in your repositories. This integration allows you to analyze, prioritize, and resolve detected issues efficiently. With any ownership model, you can optionally ingest open GitHub Advanced Security alerts (Dependabot and code scanning) during onboarding. For details refer to reference-f-github-advanced-security-ingestion.

Cortex Cloud onboards GitHub Cloud through a GitHub App and offers the following ownership models:

* [**Cortex GitHub App**](github-cloud/onboard-a-cortex-github-app.md) (recommended): The shared Palo Alto Networks-owned GitHub App. **Value:** fastest, lowest-maintenance setup with no app to create or manage. The default, pre-selected option
* [**New Customer Owned GitHub App**](github-cloud/onboard-a-new-customer-owned-github-app.md): A dedicated GitHub App owned by your GitHub organization. **Value:** tenant isolation, customer ownership, customizable permissions, and independent revocation; onboards even when organization policy blocks third-party apps
* [**Existing Customer Owned GitHub App**](github-cloud/reuse-an-existing-customer-owned-github-app.md): Reuse a Customer Owned GitHub App your organization created earlier. **Value:** avoids duplicate apps and keeps a single organization-owned app backing every integration for that GitHub organization

All types use a GitHub App with automatically rotated installation tokens and deliver identical scanning and remediation capabilities.

**Note:** For a full comparison of ownership, isolation, and post-onboarding control across the ownership models, refer to [Reference D: Ownership model comparison](#reference-d-ownership-model-comparison).

## Shared prerequisites [](#shared-prerequisites)

The following prerequisites apply to every GitHub (SaaS) onboarding type. Each onboarding type also has type-specific prerequisites listed in its own section.

| Prerequisite | Description |
| --- | --- |
| **Cortex Cloud Application Security** | An active Cortex Cloud license with the Application Security add-on |
| **Cortex Cloud user permissions** | **View/Edit** permissions for **Data Sources and Integrations** |
RBAC: **AppSec Admin** or **Instance Administrator**
 |
| **GitHub Organization Owner role**    | A GitHub account with the **Organization Owner** role in the target GitHub (SaaS) organization.                                                                                       |
