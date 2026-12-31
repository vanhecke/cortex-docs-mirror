# Bright Security
> Integrate Bright Security (Bright) to ingest Dynamic application security testing (DAST) findings into Cortex Cloud.
Applies to: APPSEC
src: application-security/application-security/onboard-data-sources/ingest-third-party-data-sources/bright-security

### Prerequisites

Before connecting Bright, confirm the following:

* **For Bright**
  * A Bright account with at least one project that has a scan defined and completed in Bright. Bright does not scan a project until you define a scan for it. The setup wizard connects only to `app.brightsec.com`
  * A Bright API token that can read the projects you plan to map, along with their scans, issues, and entry points. Create the token in Bright; see the Bright documentation for token types and scopes. See [Managing Access Scopes](https://docs.brightsec.com/docs/manage-access-scopes) in the Bright documentation\
    **Note**: If the token cannot read entry points, findings are still ingested, but the project's endpoints are not added as API endpoint assets. Each token can be used by only one Cortex Cloud integration. A token already in use by another integration is rejected.
* **For Cortex Cloud**
  * **Business applications defined in Cortex Cloud**. Bright projects map to business applications, so the applications must exist before you map them. See [applications](../../../application-security-posture-management-aspm/applications.md)
  * **Permissions**: **View/Edit** on **Data Sources & Integrations** to connect Bright and map projects, **View/Edit** on **Inventory** to create the business applications that Bright projects map to and **View/Edit** on **AppSec Policies** to create the policy that turns DAST findings into issues

### Onboarding steps

The Bright onboarding wizard has two steps: authorize, then map.

1. Navigate to **Settings > Data Sources & Integrations > + Add New**.
2. Search for **Bright Security** and select **Add** on the Bright Security tile (or add another instance).
3. On the **Connect Bright** step of the integration wizard
   1. Enter the Bright API token in API Token.
   2. Click **Authorize**.\
      **Note**: The token can be set only when you create the integration. By clicking **Authorize**, you authorize Palo Alto Networks to ingest data from the Bright public API, to perform actions such as suppression on your behalf through that API, and to process the data to deliver Palo Alto Networks services
4. On **Map Applications**
   1. In the row of each Bright project to ingest, open **Select application** and choose the Cortex Cloud business application.\
      **Note**:
      * Each row pairs a **Bright project** with its **Cortex Cloud business application** counterpart. **Unmapped projects** show **Select application**. The summary counts mapped and unmapped projects; filter with Mapped, Unmapped, or All
      * **To find an application** by name, type in **Search applications**
      * **Auto-map** and **Auto-map future projects** are two different controls. Click Auto-map to map the listed projects to their best matching applications now. Auto-map future projects, selected by default, maps Bright projects that are detected later. **To clear every mapping**, click **Remove all mappings**
      * **Decision**: auto-map or manual mapping. Keep Auto-map future projects selected to map new Bright projects without reopening the wizard. Clear it if you want to approve every mapping yourself. An incorrect automatic match attaches findings to the wrong application, and those findings then count toward that application's DAST issues
   2. Click **Save**.

### Verify the connection

1. Navigate to **Settings > Data Sources & Integrations**.
2. Search for **Bright Security** > Select the result.\
   All Bright Security connectors are displayed.
3. Locate your Bright Security instance and verify that the **Status** is **Connected**.\
   A **Warning** status means Cortex Cloud detected a problem with the connection.
4. Select your connector to open your Bright Security Instance, and review:
   1. Your integration Status, Domain, the number of mapped Applications, and Instance Type (Cloud).
   2. The list of mapped Bright projects to Cortex Cloud applications including the status of each individual application, and the Last Ingestion, which can be empty immediately after mapping.\
      **Note**: Once populated, note the **Last Bright Scan** date. You need it to locate findings

## Manage integration instances

Manage administration channels, credential rotation, and integration deletion in [third-party-integrations-lifecycle-administration-and-automation](third-party-integrations-lifecycle-administration-and-automation.md).

## Manage ingested findings

Investigate findings, prioritize issues, remediate risks, and enforce policies in [manage-the-third-party-data-lifecycle](../../../application-security-posture-management-aspm/manage-the-third-party-data-lifecycle.md).

### Next step

To understand, investigate, prioritize, and remediate Bright findings, see [manage-dynamic-application-testing-dast-issues](../../../application-security-posture-management-aspm/manage-the-third-party-data-lifecycle/manage-dynamic-application-testing-dast-issues.md).
