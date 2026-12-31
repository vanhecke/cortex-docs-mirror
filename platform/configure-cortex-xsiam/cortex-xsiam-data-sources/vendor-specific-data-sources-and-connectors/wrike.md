# Wrike
> Use Wrike data with Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/wrike, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/wrike, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/wrike

This connector requires either:

[shared B0046 B0027]

* **SaaS Posture Configuration Monitoring:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

### How to configure the Wrike connector

To access Wrike, Cortex requires the following information, which you will specify during the connection process.

* **Permanent Access Token:** A long-lived API token generated from the Wrike API console. Cortex uses this token to authenticate to the Wrike API.

[shared B0044]

#### Task 1: Generate a Wrike Permanent Access Token

1. Log in to your Wrike account at [https://www.wrike.com](https://www.wrike.com).
2. In the left sidebar, click your profile, then click **Apps & Integrations**.
3. Click the **API** tab. Wrike redirects you to the API console.
4. Click **+ App** to create a new app.
5. Enter an **App Name** and **Description**, then click **Create**.
6. Scroll down to the **Permanent access token** section and click **Get token**.
7. Enter your Wrike account password and click **Get token**.
8.  Copy the generated token immediately and store it securely in a text file.

    > The token is shown only once. You cannot retrieve it after you navigate away from this page. You must provide this value to Cortex during the onboarding process.
9. Click **Save** to save the app.

#### Task 2: Connect Wrike to Cortex

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Wrike.
4. Under **Recommended**, hover over the new Wrike integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Permanent Access Token** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Wrike is successfully connected. Confirm the **Summary** details and click **Save instance**.
