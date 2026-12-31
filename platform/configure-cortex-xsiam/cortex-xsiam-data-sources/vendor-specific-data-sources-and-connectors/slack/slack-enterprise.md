# Slack Enterprise
> Configure Slack Enterprise identity and SaaS posture monitoring for Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
Other versions: DSPM `../../../../cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/slack/slack-enterprise.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/slack/slack-enterprise, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/slack/slack-enterprise, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/slack/slack-enterprise

Secure configurations and monitor identity risks in Slack Enterprise.

This connector includes the following capabilities and sub-capabilities, if applicable:

[only XSIAM]

* **Identity Posture**: Maintain visibility and control over Slack identities, including users, groups and roles. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
* **SaaS Posture Configuration Monitoring**: Detect, monitor and alert on settings of your SAAS application. This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime, or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
  * **saas-posture-config-remediation**: Help remediate the misconfigured security settings of your SAAS application. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime, or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.

[/only]

[only CLOUD-RT]

* **Identity Posture**: Maintain visibility and control over Slack identities, including users, groups and roles. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
* **SaaS Posture Configuration Monitoring**: Detect, monitor and alert on settings of your SAAS application. This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license.
  * **saas-posture-config-remediation**: Help remediate the misconfigured security settings of your SAAS application. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license.

[/only]

[only XSIAM CLOUD-RT]

****Security Posture and Identity Posture****

[/only]

[only CLOUD-PM]

* **Identity Posture**: Maintain visibility and control over Slack identities, including users, groups and roles. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
* **SaaS Posture Configuration Monitoring**: Detect, monitor and alert on settings of your SAAS application. This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex Cloud Posture Security license, or a Cortex XSIAM Enterprise license plus the Cloud Posture add-on license.
  * **saas-posture-config-remediation**: Help remediate the misconfigured security settings of your SAAS application. This connector is available with any active Cortex XSIAM or Cortex Cloud Posture Security license.

[shared B0025]

****Security Posture****

[/only]

### How to configure the Slack Enterprise connector

Cortex connects to the Slack Enterprise API using a User OAuth Token generated from a Slack org-wide app that you create. A Slack org-wide app is deployed across all workspaces in your organization.

To access Slack Enterprise, Cortex requires the following information, which you will specify during the connection process.

* User OAuth Token

#### **Task 1: Create an App to access your Slack Enterprise Instance**

**Step 1 — Identify the administrator account**

Identify the Slack administrator account you will use to create the org-wide app.

Required permissions: The account must be assigned to the Org Admin role or a role with greater permissions, because you will install the app across all workspaces in your organization.

**Step 2 — Create the Slack app**

1. Log in to the Slack API console and navigate to the Your Apps page at [api.slack.com/apps](https://api.slack.com/apps).
2. Click **Create New App**.
3. In the Create an app dialog, select From scratch.
4. In the Name app & choose workspace dialog, enter a name for your app and select a workspace. You will configure the app in this workspace and later deploy it across your organization.
5. Click **Create App**. Slack Enterprise displays the configuration settings for your new app.

**Step 3 — Configure the app scopes and opt in to org-wide deployment**

1. Navigate to OAuth and Permissions settings and locate the Scopes section.
2. Under Bot Token Scopes, click **Add an OAuth Scope** and select **team:read**.
3. Navigate to Org Level Apps settings and click **Opt in** to the org apps program.
4. Navigate back to OAuth and Permissions settings and locate the Scopes section.
5. Under User Token Scopes, click Add an OAuth Scope and add the following scopes:
   1. admin.teams:read
   2. auditlogs:read
   3. team:read
   4. admin.users:read (required for identity scans)

**Step 4 — Install the app and copy the User OAuth token**

1. In the OAuth and Permissions settings, locate the OAuth Tokens for Your Workspace section and click Install to Organization. Slack Enterprise generates tokens for your app.
2. Copy the User OAuth token and save it to a text file.

[only XSIAM CLOUD-RT]

**Note:**
**Note**: Do not proceed until you have copied the User OAuth Token. You must provide this token during onboarding when th wizard prompts you for an API Key.

[/only]

[only CLOUD-PM]

**Note:**
**Note**: Do not proceed until you have copied the User OAuth Token. You must provide this token during onboarding when SaaS Security prompts you for an API Key.

[/only]

#### **Task 2: Connect** Slack Enterprise **to Cortex**

[only XSIAM CLOUD-RT]

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Slack Enterprise.
4. Under **Recommended**, hover over the new Slack Enterprise integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Under **Select Capabilities**, select Security Posture, Identity Posture, or both.
7. Click **Next**.
8. Under **Connection**, enter the User OAuth token in the API Key field.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that Slack Enterprise is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]

[only CLOUD-PM]

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Slack Enterprise.
4. Under **Recommended**, hover over the new Slack Enterprise integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter the User OAuth token in the API Key field.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that Slack Enterprise is successfully connected. Confirm the Summary details and click **Save instance**.

[/only]
