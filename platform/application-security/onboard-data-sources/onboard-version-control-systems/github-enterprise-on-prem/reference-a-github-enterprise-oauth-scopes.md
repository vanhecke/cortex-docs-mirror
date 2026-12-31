# Reference A: GitHub Enterprise OAuth scopes
> OAuth scopes required for GitHub Enterprise Server onboarding.
Applies to: APPSEC
src: application-security/application-security/onboard-data-sources/onboard-version-control-systems/github-enterprise-on-prem/reference-a-github-enterprise-oauth-scopes

## Reference A: GitHub Enterprise OAuth scopes

The Cortex application requires these OAuth scopes:

* **repo**: Full access to public and private repositories. Also used to read Dependabot and code scanning alerts when GitHub Advanced Security ingestion is on.
* **read:user**: Read user profile data.
* **read:repo\_hook**: Read and ping repository hooks.
* **read:org**: Read organization membership, projects, and teams.
* **read:public\_key**: List and view public keys.
* **workflow**: Add and update GitHub Actions workflow files.
* **admin:org\_hook**: Manage organization hooks created by the OAuth application.

**Note:**
The `repo` scope also manages organization-owned projects, invitations, team memberships, and webhooks.
