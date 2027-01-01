# Ping Identity
> Use the Ping Identity data in Cortex XSIAM.
Applies to: XSIAM
Other versions: CLOUD-PM CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/ping-identity.md`; CLOUD-PM `../../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/ping-identity/ping-identity.md`; CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/ping-identity/pingone/ping-identity.md`; XDR DSPM `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/ping-identity.md`; XSIAM `../../ping-identity.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/ping-identity/pingone/ping-identity

[shared B0043 B0027 B0047]

### How to configure the Ping Identity connector

To access Ping Identity, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Client ID** and **Client Secret**
* **Environment ID** and **Region**

#### Task 1: Connect to the Ping Identity API

1. Log in to Ping Identity as an administrator assigned to either the Organization Admin or Environment Admin role.
2. Create a Ping Identity worker application, which will inherit your role assignments and enable access to the API. Copy the application's Client ID and Client Secret.
3. Copy your Environment ID and Region, which are shown on your environment page in Ping Identity.
4. During onboarding, provide the following information:
   * The Client ID and Client Secret of the worker application
   * Your Environment ID and Region

#### Task 2: Connect **Ping Identity** to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for Ping Identity.
4. Under **Recommended**, hover over the new Ping Identity integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Select Capabilities**. Click **Next**.
7. Under **Connection**, provide the following:
   * **Environment ID**: Your Ping Identity Environment ID.
   * **Region**: Your Ping Identity region.
   * **Client Secret**: The Client Secret of the worker application.
   * **Client ID**: The Client ID of the worker application.
8. Click **Next**.
9. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments. Click **Next**.
10. A confirmation message indicates that Ping Identity is successfully connected. Confirm the Summary details and click **Save instance**.
