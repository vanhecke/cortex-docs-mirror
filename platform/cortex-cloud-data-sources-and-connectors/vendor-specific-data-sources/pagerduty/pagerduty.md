# PagerDuty
> Use PagerDuty data for Cortex.
Applies to: CLOUD-PM CLOUD-RT
Other versions: CLOUD-PM CLOUD-RT `../pagerduty.md`; XDR AGENTIX `../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/pagerduty.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/pagerduty.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/pagerduty/pagerduty.md`
src: cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/pagerduty/pagerduty, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/pagerduty/pagerduty

The capabilities and sub-capabilities listed for this connector are available with any active Cortex Posture Security license.

[shared B0027]

* **Security Posture**: Detect, monitor and alert on settings of your SaaS application.
  * `saas-posture-config-remediation`: Help remediate the misconfigured security settings of your SaaS application.

### How to configure the PagerDuty connector

To access PagerDuty, Cortex requires the following information, which you will specify during the connection process.

* **User**: The username or email address of the administrator account.\
  Required Permissions: The user must be the PagerDuty Account Owner.
* **Password**: The password for the administrator account.
* **PagerDuty Subdomain**: If your account has a personalized PagerDuty subdomain, the name of the subdomain.
* **Region**: PagerDuty manages data centers in different geographical regions. You must specify your service region.

If you are using Okta as your identity provider, you must also provide:

* **Okta subdomain**: The Okta subdomain for your organization, included in the login URL that Okta assigned to your organization.
* **Okta 2FA secret**: A key used to generate one-time passcodes for MFA.

If you are using Azure Active Directory (AD) as your identity provider, you must also provide:

* **Azure 2FA secret**: A key used to generate one-time passcodes for MFA.

[only CLOUD-PM]

As you complete the following steps, make note of the values of the items described in the preceding tables. You will need to enter these values during onboarding to access your PagerDuty instance from Cortex Cloud

[/only]

[only CLOUD-RT]

As you complete the following steps, make note of the values of the items described in the preceding tables. You will need to enter these values during onboarding to access your PagerDuty instance from Cortex Cloud.

[/only]

#### **Task 1: Gather** PagerDuty account information

1. Identify the administrator account that Cortex will use to access your PagerDuty instance. The administrator must be the PagerDuty Account Owner. Cortex needs Account Owner permissions to monitor your PagerDuty instance.
2. Determine whether you want Cortex to log in to the administrator account directly, or through an identity provider. Using an identity provider adds an extra layer of security by requiring MFA using one-time passcodes. You can use Okta or Microsoft Azure as the identity provider.
   * (For Okta login): Identify your Okta subdomain, then generate and copy an MFA secret key
   * (For Microsoft Azure login): Enable third-party software OATH tokens for the administrator account, then configure the account for MFA and copy the MFA secret key.
3. Determine if your organization has a personalized PagerDuty subdomain. You can determine this from your PagerDuty URL. If you have a personalized subdomain, it is prepended to your PagerDuty URL (for example, \<subdomain>.pagerduty.com). If you have a personalized subdomain, make note of it before you continue to the next step. You must provide this information to Cortex during the onboarding process. If you do not have a personalized subdomain, leave the associated field blank during the data connection process.
4. Make note of your PagerDuty service region, which you can determine from your PagerDuty URL after you log in to your account. If the URL contains the string _eu_, your region is the European Union (EU). If the URL does not contain a region code, your region is the United States (US).

#### **Task 2: Connect** PagerDuty **to Cortex** Cloud

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for PagerDuty.
4. Under **Recommended**, hover over the new PagerDuty integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter the following administrator credentials:
   * Email
   * Password
   * MFA Secret Key
   * Okta Subdomain
   * PagerDuty Subdomain
   * Region
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that PagerDuty is successfully connected. Confirm the Summary details and click **Save instance**.
