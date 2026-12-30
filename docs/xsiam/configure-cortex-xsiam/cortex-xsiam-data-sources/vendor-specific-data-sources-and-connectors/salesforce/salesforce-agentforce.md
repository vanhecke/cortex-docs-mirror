# Salesforce Agentforce

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Salesforce > Salesforce Agentforce
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/salesforce/salesforce-agentforce
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/salesforce/salesforce-agentforce
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Use Salesforce Agentforce data with Cortex XSIAM.

This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* Agent Security Scanning

### How to configure the Salesforce Agentforce connector

To access Salesforce Agentforce, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Instance URL:** Your Salesforce organization's My Domain URL, in the format `https://your-domain.my.salesforce.com`.
* **Client ID:** The Consumer Key generated when you create a Connected App or External Client App in Salesforce. Cortex XSIAM uses this value to identify your integration.
* **Client Secret:** The Consumer Secret generated for your Connected App or External Client App. Cortex XSIAM uses the Client ID and Client Secret to authenticate to the Salesforce Agentforce API.

Perform the following procedures in the order that they appear below.

#### Task 1: Identify Your Instance URL

1. Log in to your Salesforce organization.
2. Click the gear icon in the top-right corner and select **Setup**.
3. In the **Quick Find** box, type `My Domain` and select **My Domain**.
4. Copy the value listed under **Current My Domain URL** and store it in a text file.

#### Task 2: Create a Connected App

1. Log in to your Salesforce organization.
2. Click the gear icon in the top-right corner and select **Setup**.
3. In the **Quick Find** box, search for and select **App Manager** (or **External Client App Manager** if using External Client Apps).
4. Click **New Connected App** (or create a new External Client App).
5. Complete the required fields:
   * **Connected App Name:** Enter a descriptive name for your app.
   * **Contact Email:** Enter a contact email address.
6. Under **API (Enable OAuth Settings)**, select the **Enable OAuth Settings** checkbox.
7. Configure the following settings:
   * **Callback URL:** Enter a valid callback URL (for example, the standard Salesforce login URL).
   * **OAuth Scopes:** Select the scopes required for Agentforce, such as **Full access (full)** and **Perform requests at any time (refresh_token, offline_access)**.
   * **OAuth Flows:** Enable **Client Credentials Flow** or JWT-based authentication as required by your integration.
8.  Click **Save**, then click **Continue**.

    > Changes may take up to 10 minutes to take effect in Salesforce.

#### Task 3: Retrieve Your Client ID and Client Secret

1. Navigate to **Setup** → **App Manager** and locate the app you created in Task 2.
2. Click the dropdown arrow next to your app and select **View**.
3. Click **Manage Consumer Details** (or **Consumer Key and Secret**).
4. Salesforce prompts you to verify your identity. Enter the verification code sent to your registered email address or authenticator app.
5.  Copy the **Consumer Key** (your Client ID) and **Consumer Secret** (your Client Secret) and store them securely in a text file.

    > Do not continue to the next step unless you have copied both values. You must provide them to Cortex XSIAM during the onboarding process.

#### Task 4: Connect Salesforce Agentforce to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Salesforce Agentforce.
4. Under **Recommended**, hover over the new Salesforce Agentforce integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Agentforce Security Scanning** under **Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Instance URL**, **Client ID**, and **Client Secret** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Salesforce Agentforce is successfully connected. Confirm the **Summary** details and click **Save instance**.
