# Nintex Workflow Cloud
> Use Nintex Workflow Cloud data with Cortex XSIAM.
Applies to: XSIAM
Other versions: CLOUD-PM `../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/nintex-workflow-cloud.md`; CLOUD-PM `../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/nintex-workflow-cloud/nintex-workflow-cloud.md`; CLOUD-RT `../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/nintex-workflow-cloud~cloud-rt.md`; XSIAM `../nintex-workflow-cloud.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/nintex-workflow-cloud/nintex-workflow-cloud

[shared B0043 B0027 B0046]

### How to configure the Nintex Workflow Cloud connector

Cortex XSIAM supports Nintex Workflow Cloud accounts assigned to the Global Administrator role.

To access Nintex Workflow Cloud, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Client ID:** The unique identifier for the app you create in Nintex Workflow Cloud. Cortex XSIAM uses this value to identify your integration.
* **Client Secret:** The secret key associated with your Nintex Workflow Cloud app. Cortex XSIAM uses the Client ID and Client Secret to authenticate to the Nintex Workflow Cloud API.

[shared B0040]

#### Task 1: Create an App in Nintex Workflow Cloud

1. Log in to a Nintex Workflow Cloud account assigned to the **Global Administrator** role.
2. Navigate to **Settings** → **Apps and Tokens**.
3. Click **Add** to create a new app.
4.  Copy the **Client ID** and **Client Secret** associated with your app and store them securely in a text file.

    > Do not continue to the next step unless you have copied both values. You must provide them to Cortex XSIAM during the onboarding process.

#### Task 2: Connect Nintex Workflow Cloud to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Nintex Workflow Cloud.
4. Under **Recommended**, hover over the new Nintex Workflow Cloud integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Client ID** and **Client Secret** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Nintex Workflow Cloud is successfully connected. Confirm the **Summary** details and click **Save instance**.
