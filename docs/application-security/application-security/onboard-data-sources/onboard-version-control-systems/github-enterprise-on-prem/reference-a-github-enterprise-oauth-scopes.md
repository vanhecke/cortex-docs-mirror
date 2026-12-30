# Reference A: GitHub Enterprise OAuth scopes

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > GitHub Enterprise (On-Prem) > Reference A: GitHub Enterprise OAuth scopes
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/github-enterprise-on-prem/reference-a-github-enterprise-oauth-scopes
Products: cortex-cloud, appsec
Summary: OAuth scopes required for GitHub Enterprise Server onboarding.
## Reference A: GitHub Enterprise OAuth scopes

The Cortex application requires these OAuth scopes:

* **repo**: Full access to public and private repositories. Also used to read Dependabot and code scanning alerts when GitHub Advanced Security ingestion is on.
* **read:user**: Read user profile data.
* **read:repo_hook**: Read and ping repository hooks.
* **read:org**: Read organization membership, projects, and teams.
* **read:public_key**: List and view public keys.
* **workflow**: Add and update GitHub Actions workflow files.
* **admin:org_hook**: Manage organization hooks created by the OAuth application.

> **Note:** The `repo` scope also manages organization-owned projects, invitations, team memberships, and webhooks.
