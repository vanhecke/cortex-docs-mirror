# Sentry
> Use Sentry data in Cortex Cloud Runtime Security.
Applies to: CLOUD-RT
Other versions: CLOUD-PM `sentry.md`; CLOUD-PM `sentry/sentry.md`; XSIAM `../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/sentry.md`; XSIAM `../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/sentry/sentry.md`
src: cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/sentry

[shared B0043 B0027]

* **Security Posture**: Detect, monitor and alert on settings of your SAAS application.
  * **saas-posture-config-remediation**: Help remediate the misconfigured security settings of your SAAS application.
* **Identity Posture:** Maintain visibility and control over Sentry identities, including users, groups, roles, and privileges.

### How to configure the Sentry connector

Cortex Cloud Runtime Security supports the Sentry _Business Plan_ account type.

To access Sentry, Cortex Cloud Runtime Security requires the following information, which you will specify during the connection process.

* **Personal Token**: A personal access token generated from a Sentry account. This unique alphanumeric string gives SaaS Security read-only access to organization and member data for a Sentry organization.

#### **Task 1: Generate a personal access token**

1. Identify the Sentry account you will use to generate the token.\
   Required permissions: No elevated permissions are required, but the account must be a member of the organization you want Cortex Cloud Runtime Security to scan.
2. Open a browser to the [Sentry login page](https://sentry.io/auth/login/) and log in to the account you identified.
3. On the Sentry dashboard, open the account drop-down menu in the upper-left corner and select Personal Tokens.
4. On the Personal Tokens page, click **Create New Token**.
5. Select the following permission scopes for the token:
   * member:read
   * org:read
6. Enter a name for the token — for example, SaaS-Security-Integration-Token — then click **Create Token**.
7. Copy the personal access token and save it to a text file. Do not proceed to the next step until you have copied the personal token. You must provide this token during the onboarding process.

#### **Task 2: Connect** Sentry **to Cortex Cloud Runtime Security**

1. In Cortex Cloud Runtime Security, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Sentry.
4. Under **Recommended**, hover over the new Sentry integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Under **Select Capabilities**, select Security Posture, Identity Posture, or both.
7. Click **Next**.
8. Under **Connection**, enter the API key and personal access token details.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that Sentry is successfully connected. Confirm the Summary details and click **Save instance**.
