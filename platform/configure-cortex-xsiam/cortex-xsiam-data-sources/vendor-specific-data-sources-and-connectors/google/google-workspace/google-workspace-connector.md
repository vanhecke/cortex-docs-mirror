# Google Workspace connector
> Use Google Workspace with Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT DSPM
Other versions: AGENTIX `../../../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/google/google-workspace/google-workspace-connector.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/google/google-workspace/google-workspace-connector, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/google/google-workspace/google-workspace-connector, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/google/google-workspace/google-workspace-connector, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/google/google-workspace/google-workspace-connector

Secure sensitive data, monitor identity risks, and ensure compliance across your Google Workspace environment.

[shared B0027]

[only XSIAM]

* **Automation and Remediation:** Run automation and remediation actions against Google Drive. This capability is available with any active Cortex AgentiX or Cortex XSIAM license.
* **Data Security:** Scan and protect Google Workspace data across Drive, Gmail, and shared resources. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license. Google Workspace content is classified into four exposure categories:
  * **Internal**: Documents that are not shared or are shared only with specific members of the organization.
  * **Organization-Wide**: Documents shared with all members of the organization, such as through a “People in your organization” link or tenant-wide permissions.
  * **External**: Documents shared with one or more users outside the organization.
  * **Public**: Documents with an anonymous sharing link enabled, allowing anyone with the link to access them.
* **Identity Posture:** Maintain visibility and control over Google Workspace identities, including users, groups, roles, and privileges. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Groups:** Ingest user groups from Google Workspace. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Privileges:** Ingest privileges from Google Workspace. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Roles:** Ingest roles from Google Workspace. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Users:** Ingest users from Google Workspace. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.

**Data Security**

[/only]

[only CLOUD-PM]

* **Data Security:** Scan and protect Google Workspace data across Drive, Gmail, and shared resources. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license. Google Workspace content is classified into four exposure categories:
  * **Internal**: Documents that are not shared or are shared only with specific members of the organization.
  * **Organization-Wide**: Documents shared with all members of the organization, such as through a “People in your organization” link or tenant-wide permissions.
  * **External**: Documents shared with one or more users outside the organization.
  * **Public**: Documents with an anonymous sharing link enabled, allowing anyone with the link to access them.
* **Identity Posture:** Maintain visibility and control over Google Workspace identities, including users, groups, roles, and privileges. This capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Groups:** Ingest user groups from Google Workspace. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Privileges:** Ingest privileges from Google Workspace. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Roles:** Ingest roles from Google Workspace. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.
  * **Users:** Ingest users from Google Workspace. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, or Cortex Data Security license.

[/only]

[only CLOUD-RT DSPM]

* **Data Security:** Scan and protect Google Workspace data across Drive, Gmail, and shared resources. This capability is available with any active Cortex Posture Security, Cortex, or Cortex license. Google Workspace content is classified into four exposure categories:
  * **Internal**: Documents that are not shared or are shared only with specific members of the organization.
  * **Organization-Wide**: Documents shared with all members of the organization, such as through a “People in your organization” link or tenant-wide permissions.
  * **External**: Documents shared with one or more users outside the organization.
  * **Public**: Documents with an anonymous sharing link enabled, allowing anyone with the link to access them.
* **Identity Posture:** Maintain visibility and control over Google Workspace identities, including users, groups, roles, and privileges. This capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
  * **Groups:** Ingest user groups from Google Workspace. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
  * **Privileges:** Ingest privileges from Google Workspace. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
  * **Roles:** Ingest roles from Google Workspace. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
  * **Users:** Ingest users from Google Workspace. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.

[/only]

To configure this connector, follow these steps:

**Warning:**
**Prerequisite**

**RBAC permissions**: Requires **View/Edit** permissions for **Log Collections**, **Data Sources**, and **Integrations** (under **Configurations & Data Collections**).

### How to configure the Google Workspace connector

Perform the following procedures in the order listed below.

#### Task 1. Enable the Google Drive API

1. Sign in to the Google Cloud Console with an account that has the following administrative privileges: Users → user → Admin Roles and privileges → Role=Super Admin.
2. From the project selector, select an existing project or create a new project.
3. Go to **APIs & Services** > **Library**.
4. Search for **Google Drive API**.
5. Select **Google Drive API**, and click **Enable**.

[only XSIAM CLOUD-PM CLOUD-RT]

#### Task 2. Create a Service Account and Generate a JSON Key

[/only]

[only DSPM]

#### Task 2. Create a Google Service Account and Generate a JSON Key

[/only]

1. Log in to [`https://console.cloud.google.com/`](https://console.cloud.google.com/) using the super admin user credentials.
2. Go to **APIs & Services** > **Credentials**.
3. Click **Create Credentials**, and select **Service Account**.
4.  Enter a descriptive name for the service account.

    **Note:** The **Service account ID** is generated automatically based on the service account name.
5. Click **Create and Continue**, and then click **Done**.
6. Locate the newly created **service account** and open its details.
7. Select the **Keys** tab.
8. Select **Add Key** > **Create new key**.
9. Select **JSON**, and click **Create**.
10. Copy the **Client Id** and download the generated JSON key file and securely store it on your local machine.
11. Navigate to **APIs & Services** -> **Enabled APIs & services**.
12. Click **+ Enable APIs and services**.
13. Search for **Admin SDK API** and enable it.

#### Task 3. Configure Domain wide Delegation permissions

1. Navigate to [`https://admin.google.com/`](https://admin.google.com/).
2. Navigate to **Security** -> **Access and data control** -> **API controls**.
3. Click on **MANAGE DOMAIN WIDE DELEGATION**.
4. Click on **Add new**.
5. Provide the new **Service Account UniqueId** created above, add all the below scopes, and click **AUTHORIZE**:

[only XSIAM]

**Scopes required by Identity and Data Security:**

* [https://www.googleapis.com/auth/admin.directory.customer.readonly](https://www.googleapis.com/auth/admin.directory.customer.readonlyhttps://www.googleapis.com/auth/admin.directory.user.readonlyhttps://www.googleapis.com/auth/admin.directory.group.readonlyhttps://www.googleapis.com/auth/admin.directory.group.member.readonlyhttps://www.googleapis.com/auth/admin.directory.rolemanagement.readonlyhttps://www.googleapis.com/auth/drive)
* [https://www.googleapis.com/auth/admin.directory.user.readonly](https://www.googleapis.com/auth/admin.directory.customer.readonlyhttps://www.googleapis.com/auth/admin.directory.user.readonlyhttps://www.googleapis.com/auth/admin.directory.group.readonlyhttps://www.googleapis.com/auth/admin.directory.group.member.readonlyhttps://www.googleapis.com/auth/admin.directory.rolemanagement.readonlyhttps://www.googleapis.com/auth/drive)
* [https://www.googleapis.com/auth/admin.directory.group.readonly](https://www.googleapis.com/auth/admin.directory.customer.readonlyhttps://www.googleapis.com/auth/admin.directory.user.readonlyhttps://www.googleapis.com/auth/admin.directory.group.readonlyhttps://www.googleapis.com/auth/admin.directory.group.member.readonlyhttps://www.googleapis.com/auth/admin.directory.rolemanagement.readonlyhttps://www.googleapis.com/auth/drive)
* [https://www.googleapis.com/auth/admin.directory.group.member.readonly](https://www.googleapis.com/auth/admin.directory.customer.readonlyhttps://www.googleapis.com/auth/admin.directory.user.readonlyhttps://www.googleapis.com/auth/admin.directory.group.readonlyhttps://www.googleapis.com/auth/admin.directory.group.member.readonlyhttps://www.googleapis.com/auth/admin.directory.rolemanagement.readonlyhttps://www.googleapis.com/auth/drive)
* [https://www.googleapis.com/auth/admin.directory.rolemanagement.readonly](https://www.googleapis.com/auth/admin.directory.customer.readonlyhttps://www.googleapis.com/auth/admin.directory.user.readonlyhttps://www.googleapis.com/auth/admin.directory.group.readonlyhttps://www.googleapis.com/auth/admin.directory.group.member.readonlyhttps://www.googleapis.com/auth/admin.directory.rolemanagement.readonlyhttps://www.googleapis.com/auth/drive)
* [https://www.googleapis.com/auth/drive](https://www.googleapis.com/auth/admin.directory.customer.readonlyhttps://www.googleapis.com/auth/admin.directory.user.readonlyhttps://www.googleapis.com/auth/admin.directory.group.readonlyhttps://www.googleapis.com/auth/admin.directory.group.member.readonlyhttps://www.googleapis.com/auth/admin.directory.rolemanagement.readonlyhttps://www.googleapis.com/auth/drive)

**Scopes required by Logs Ingestion:**

* [https://www.googleapis.com/auth/admin.reports.audit.readonly](https://www.googleapis.com/auth/admin.reports.audit.readonlyhttps://www.googleapis.com/auth/admin.reports.usage.readonly)
* [https://www.googleapis.com/auth/admin.reports.usage.readonly](https://www.googleapis.com/auth/admin.reports.audit.readonlyhttps://www.googleapis.com/auth/admin.reports.usage.readonly)

#### Task 4. Configure the Google Workspace logs and data Ingestion

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

**Scopes required by Identity and Data Security**

[`https://www.googleapis.com/auth/admin.directory.customer.readonly`](https://www.googleapis.com/auth/admin.directory.customer.readonly)[`https://www.googleapis.com/auth/admin.directory.user.readonly`](https://www.googleapis.com/auth/admin.directory.user.readonly)[`https://www.googleapis.com/auth/admin.directory.group.readonly`](https://www.googleapis.com/auth/admin.directory.group.readonly)[`https://www.googleapis.com/auth/admin.directory.group.member.readonly`](https://www.googleapis.com/auth/admin.directory.group.member.readonly)[`https://www.googleapis.com/auth/admin.directory.rolemanagement.readonly`](https://www.googleapis.com/auth/admin.directory.rolemanagement.readonly)[`https://www.googleapis.com/auth/drive`](https://www.googleapis.com/auth/drive)

**Scopes required by Logs Ingestion**

[`https://www.googleapis.com/auth/admin.reports.audit.readonly`](https://www.googleapis.com/auth/admin.reports.audit.readonly)[`https://www.googleapis.com/auth/admin.reports.usage.readonly`](https://www.googleapis.com/auth/admin.reports.usage.readonly)

[/only]

[only CLOUD-PM]

#### 4. Configure the Google Workspace logs and data Ingestion in Cortex

[/only]

[only CLOUD-RT DSPM]

#### Task 4. Configure the Google Workspace logs and data Ingestion

[/only]

Before configuring Google Workspace, enable the Google Workspace logs ingestion to collect the Management Activity logs required for workspace scanning.

[only XSIAM]

For detailed configuration steps, see [Configure the Google workspace logs ingestion](ingest-logs-and-data-from-google-workspace.md).

[/only]

[only CLOUD-PM]

For detailed configuration steps, see Configure the Google workspace logs ingestion.

[/only]

[only CLOUD-RT DSPM]

For detailed configuration steps, see [Configure the Google workspace logs ingestion.](ingest-logs-and-data-from-google-workspace.md)

[/only]

#### Task 5. Configure Google Workspace connector in Cortex

[only XSIAM CLOUD-RT]

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Source** **& Integrations** page, search for **Google Workspace**, hover over it, and click **Add**.
4. Set up your Google Workspace instance by following the wizard steps in the following tabs.

[/only]

[only XSIAM]

**Capabilities tab:**

* Enter a unique name for the new connector instance.
* Select **Data Security** and **Identity Posture**.
* Click **Next**.

**Connection tab:**

* Locate the **Google Workspace Admin Email** field.
* Enter your Google Workspace administrator email address.
* Click **Apply**.
* Upload the JSON credentials file that you generated earlier.
* Click **Test** to validate the connection.
* If the connection is successful, the status displays a green **Verified** indicator.
* Click **Next**.

**Summary tab:**

* Verify that all selected capabilities display a **Connected** status.
* If validation succeeds, the wizard displays a **Verification Success** message.
* Click **Create Instance** to create the Google Workspace connector.

[/only]

[only CLOUD-PM]

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Source** page, search for **Google Workspace**, hover over it, and click **Add**.
4. Set up your Google Workspace instance by following the wizard steps in the following tabs.

[/only]

[only DSPM]

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Source** **& Integrations** page, search for **Google Workspace**, hover over it, and click **Add**.
4. Set up your Google Workspace instance by following the wizard steps in the following tabs.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

**Capabilities tab**

1. Enter a unique name for the new connector instance.
2. Select **Data Security** and **Identity Posture**.
3. Click **Next**.

**Connection tab**

[/only]

[only CLOUD-PM CLOUD-RT]

1. Locate the **Google Workspace Admin Email** field.
2. Enter your Google Workspace administrator email address.
3. Click **Apply**.
4. Upload the JSON credentials file that you generated earlier.
5. Click **Test** to validate the connection.
6. If the connection is successful, the status displays a green **Verified** indicator.
7. Click **Next**.

[/only]

[only DSPM]

1. On the **Connection** tab, locate the **Google Workspace Admin Email** field.
2. Enter your Google Workspace administrator email address.
3. Click **Apply**.
4. Upload the JSON credentials file that you generated earlier.
5. Click **Test** to validate the connection.
6. If the connection is successful, the status displays a green **Verified** indicator.
7. Click **Next**.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

**Summary tab**

[/only]

[only CLOUD-PM CLOUD-RT]

1. Verify that all selected capabilities display a **Connected** status.
2. If validation succeeds, the wizard displays a **Verification Success** message.
3. Click **Create Instance** to create the Google Workspace connector.

[/only]

[only DSPM]

1. On the **Summary** tab, verify that all selected capabilities display a **Connected** status.
2. If validation succeeds, the wizard displays a **Verification Success** message.
3. Click **Create Instance** to create the Google Workspace connector.

[/only]

#### Task 6. (Optional) Post verification

After the configuration is complete, verify asset discovery and data security findings.

#### 1. Verify Discovered Assets

* Go to **Inventory** > **All Assets**.
* Filter the asset list by setting **Provider** to **Google Workspace**.
* Verify that Cortex discovers the following supported asset types:
  * **Google Personal Drive:** Individual user drives that contain personal files, documents, and private folder structures.
  * **Google Shared Drive:** Organization-owned shared drives used to store collaborative documents and project content.

#### 2. Verify Security and Policy Findings

* Select an asset to open its details panel.
* Click the **Overview** tab to review general metadata, file counts, and finding details.
* Go to **Findings** to review detected security findings, including:
  * **Sensitive Data Exposure:** PII, credit card numbers (PCI), Social Security numbers (SSNs), or proprietary source code detected in Google Docs, Sheets, Slides, or PDF attachments.
  * **External and Public Sharing Risks:** Files shared publicly through links, such as **Anyone with the link**, or files shared with external third-party email domains.
  * **Orphaned or Unowned File Risks:** Files owned by deleted or suspended user accounts.

#### Troubleshooting

1. **Connector Health Monitoring**

If the connector health status shows a **Warning** or **Error**, follow the instructions displayed in the **Connector Health** dialog box in the console. If the issue persists, contact Support for further assistance.

2. **Forward Scan / Real-Time Events**

Customer needs to make sure that Google Workspace logs and data Ingestion is onboarded with the same credentials as the connector.
