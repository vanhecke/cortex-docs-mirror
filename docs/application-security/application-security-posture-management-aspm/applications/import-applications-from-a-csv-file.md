# Import applications from a CSV file

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Business applications > Import applications from a CSV file
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/applications/import-applications-from-a-csv-file
Products: cortex-cloud, appsec
Summary: Bring your existing application inventory into Cortex Cloud with its business context attached.
Importing a CSV file allows you to bring your existing application inventory into Cortex Cloud with its critical business context attached—metadata such as who owns the application, its operational state, risk posture, deployment type, and data classification. It is the recommended approach when you maintain application definitions outside Cortex Cloud and need to establish or refresh many applications in a single operation. Each row in the file defines one application: the assets it includes, and its business metadata.

For the full column contract, see reference-a-csv-column-contract.

#### Available workflows

The [tenant (UI)](import-applications-from-a-csv-file/tenant-ui-workflow.md) and [API ](import-applications-from-a-csv-file/api-workflow.md)workflow offer different capabilities depending on your integration needs.

### Prerequisites

**For the tenant workflow**

* **Onboarded data source**: At least one onboarded code or cloud data source
* **Permissions**: Asset inventory **View** and **Edit** permissions

**For the API workflow**

* **Role**: A Cortex Cloud API key with the AppSec Admin role
* **Base URL**: The tenant-specific API base URL. Refer to API docs for more information.

**For both workflows**

* **Asset discovery**: Every repository, cluster, cloud account, or resource tag referenced in your file must already be discovered in your tenant. If a row lists an asset that is not yet discovered, the application is not created, even when the row's other assets are discovered
* **Quota**: Available application quota for new applications. You must have an available application quota (the default ceiling is 5,000 applications per tenant)\
  Note: API imports that only update existing applications still work, as updates do not consume quota

**Note**: Assets are checked after the import result is shown, while the applications are being created. Therefore, the import result can include applications that are not created, and you are not notified. Check the application list after each import.

### Next steps

* tenant-ui-workflow
* api-workflow
* references
