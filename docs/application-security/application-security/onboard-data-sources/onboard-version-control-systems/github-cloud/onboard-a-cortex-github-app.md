# Onboard the shared Cortex GitHub App

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > GitHub SaaS > Onboard the shared Cortex GitHub App
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/github-cloud/onboard-a-cortex-github-app
Products: cortex-cloud, appsec
Summary: Connect a GitHub organization with the shared Cortex GitHub App.
Connect your GitHub Cloud organization using the shared, centrally-managed Cortex GitHub App.

## Prerequisites

* Fulfill the [#shared-prerequisites](../../onboard-version-control-systems.md)
* Confirm that your GitHub organization permits third-party GitHub App installations. If your organization blocks third-party apps, use the new Customer Owned GitHub App path instead

## Permissions

The shared Cortex GitHub App requires the following GitHub App permissions:

* **Read** access to: Dependabot alerts, actions, actions variables, administration, deployments, discussions, metadata, packages, repository hooks, secret scanning alerts, secrets, and security events
* **Read and write** access to: checks, code, commit statuses, issues, and pull requests

For the full permission-to-purpose mapping, see reference-a-shared-cortex-github-app-permissions.

## Onboarding steps

1. In your Cortex tenant.
   1. Select **Settings > Data Sources & Integrations**, select **+ Add New.**
   2. Search for **GitHub (SaaS)**, hover over the card and click **Add**, or **Add Another Instance** if an instance is already onboarded.
   3. On the **Configure account** step of the onboarding wizard, select **Cortex GitHub App**. The **Cortex GitHub App** option is pre-selected and marked **Recommended**.
   4. Select **Authorize**.\
      Cortex Cloud redirects you to GitHub (SaaS) to install and authorize Application Security on GitHub (SaaS).
2. Install and authorize Cortex AppSec on GitHub.
   1. Select the GitHub organization where you want to install Application Security.
   2. Review the requested permissions and select repository access for Application Security: **All repositories** (applies to all current and future repositories) or **Only selected repositories**.\
      This GitHub access scope determines which repositories the shared Cortex GitHub App can access; you select which accessible repositories Cortex Cloud scans in a later wizard step.
   3. Select **Install & Authorize**, then return to Cortex Cloud.
3. In your Cortex tenant.
   1. On the **Select Repositories** step, select the repositories to onboard, then select **Next**.
   2. (Optional) On the **Advanced Security (Optional)** step, turn on **Enable GitHub Advanced Security ingestion** to ingest open Dependabot (SCA) and code scanning (SAST) alerts from GitHub. Choose the scan types and the repositories. For details, refer to reference-f-github-advanced-security-ingestion. To skip GHAS ingestion, leave the toggle off.
   3. Select **Finish** to create the integration.

> **Note:** The shared Cortex GitHub App authenticates with GitHub App installation tokens that Cortex Cloud rotates automatically. No token maintenance is required after onboarding.

## Verify and manage integrations

After onboarding, [verify the connection and manage your GitHub (SaaS) integration](post-onboarding-management-and-verification.md) from the integrations list.
