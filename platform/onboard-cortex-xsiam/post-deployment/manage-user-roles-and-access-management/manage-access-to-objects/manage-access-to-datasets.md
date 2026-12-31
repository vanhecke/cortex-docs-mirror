# Manage access to datasets
> Manage Cortex user-managed dataset access with role permissions, object sharing, owners, editors, and viewers.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
src: cortex-xsiam/onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets, cortex-xdr/onboard-cortex-xdr/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets, data-security-documentation/onboard-and-configure/post-onboarding/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets, cortex-agentix/configure-cortex-agentix/users-and-roles-management/manage-access-to-objects/manage-access-to-datasets

Review the following:

* Manage access to objects

The **Dataset Management** page serves as the central repository for your user-defined data. By using object-level access, you can ensure that specific datasets, such as sensitive Lookups or Correlation results, are only accessible to authorized users and user groups. By default, newly created datasets are **Restricted**.

**Warning:**
**Prerequisite**

*   **Configure tenant-level settings**: An administrator must first establish the sharing framework under **Settings** → **Configurations** → **Access Management** → **Objects**.\
    The configuration of these settings defines the authorized sharing workflows for datasets in the **Dataset Management** page, including the options that appear to users when right-clicking a dataset in the table:

    * **Owners can Share objects they created** (default): Grants owners the ability to share datasets with specific users and user groups to the dataset's access list. In the **Dataset Management** page, this enables the **Share** option.
    * **Owners and editors can change the general access** (default): Allows owners and any user with Editor access to manage **General access** (**Public** vs. **Restricted**). In the **Dataset Management** page, this replaces the **Share** option with the **Manage Access** option.
    * **Default access for newly created objects**: New datasets follow the access level defined in your tenant settings, which defaults to **Restricted**.

[only XSIAM]

    For more information on these tenant-level configurations, see Manage access to objects.
* Define Scope-Based Access Control (SBAC): While object-level sharing grants access to the dataset's configuration and ability to be queried, users must also have the appropriate SBAC permissions to view the actual data rows within the dataset. For more information on defining SBAC, see [Manage user scope](../manage-user-scope.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM AGENTIX]

For more information on these tenant-level configurations, see Manage access to objects.

* Define Scope-Based Access Control (SBAC): While object-level sharing grants access to the dataset's configuration and ability to be queried, users must also have the appropriate SBAC permissions to view the actual data rows within the dataset. For more information on defining SBAC, see [Manage user scope](../../../../onboard-cortex-xdr/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

[/only]

### Implicit sharing and dependencies

Sharing is not inherited across dependent objects; each layer must be shared explicitly to ensure successful execution.

* **Dataset views**: Sharing a Dataset View does not automatically share the underlying User, Lookup, or Raw datasets it queries. A user with **Viewer** access to a Dataset View can run the view and see its results, but a direct query against an underlying dataset will fail unless that specific dataset is also shared with them.
* **Correlation rules**: If you create a correlation rule that uses **Save to dataset** to write to a dataset, you must be the **Owner** or **Editor** of that target dataset. If your Editor access is later revoked, the rule continues to evaluate, but the write action will fail.
* **Query Library**: Sharing a saved query does not grant access to the datasets it references. A user can view and edit the saved query text, but running it will fail at runtime with a "dataset not found" or "access denied" error if the user lacks explicit access to the underlying dataset.

### Correlation rules and scheduled queries

Background executions, such as active correlation rules (using **Save to dataset**) and scheduled queries, run with system-level privileges and therefore bypass object-level dataset permissions at runtime. This means a scheduled query or correlation rule can write to or query a **Restricted** dataset even if the configuring user lacks explicit **Editor** or **Viewer** access. Per-object enforcement applies strictly to real-time, ad-hoc query executions.

To reduce the risk of bypassing dataset permissions, Cortex performs a validation check when a scheduled query or correlation rule is created or modified. If the creator does not have **Editor**/**Owner** rights to the target dataset (or the **Create Datasets** permission when the dataset does not yet exist), they are blocked from saving the rule or query. Administrators should treat the creation of scheduled queries and correlation rules as highly privileged actions.

### Supported dataset types

Per-object access applies strictly to user-managed datasets:

* **Lookup datasets**: Key-value pairs created through upload (CSV/JSON) to Cortex Query Language (XQL) `target`, API, or data sources/connectors.
* **User datasets**: Custom datasets generated via XQL `target` command or Notebooks SDK.
* **Dataset views**: Virtual representations of data built via XQL queries in Cortex.
* **Correlation datasets**: Generated via Correlation Rules (**Save to dataset**).

[only XSIAM]

**Note:**
System-managed datasets, Raw, System, Snapshot, and External (Federated Search), continue to be managed through existing role-to-dataset mappings in **Settings** → **Configurations** → **Access Management** → **Roles** under **Datasets**.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM AGENTIX]

**Note:**
System-managed datasets, Raw, System, and Snapshot, continue to be managed through existing role-to-dataset mappings in **Settings** → **Configurations** → **Access Management** → **Roles** under **Datasets**.

[/only]

### How access impacts XQL Search

The permissions assigned to your role, combined with the ownership of specific datasets, directly change the tools available to you while working in XQL Search:

* **Visibility and autocomplete**: Your XQL Search view is personalized. You will only see and receive autocomplete suggestions for datasets where you are the **Owner**, or those shared with you as a **Viewer** or **Editor**, or marked as **Public**.
* **Writing data**: Running a query with target type = dataset or target type = lookup against an existing dataset requires **Editor** or **Owner** access. This prevents users with only **Viewer** access from unintentionally modifying or appending data to datasets maintained by other teams. If you only have **Viewer** access, the query will fail with a permission error.
* **Dynamic creation**: If a target dataset does not exist when a query is executed, the system creates it only if your role has the **Create Datasets** permission. The system dynamically creates the dataset, assigns you as the **Owner**, and applies the initial access state defined in your tenant-level settings (**Restricted** by default).

### How to configure access to datasets

Setting up access involves enabling role capabilities and then defining the audience for individual dataset objects.

**Step 1: Define role capabilities**

Role-level permissions act as the "master switch" and determine what actions a user can take in the Dataset Management page.

1. Select **Settings** → **Configurations** → **Access Management** → **Roles**.
2. Right-click the relevant user role and select **Edit Role**.
3. Under **Components**, expand **Data Management**.
4. Set **Dataset Management** to **Enabled**.
5. Assign specific capabilities:
   * **Create Datasets**: Enables the user to create new supported dataset types. The user who performs this action becomes the **Owner** and the dataset is assigned an initial access state based on your tenant-level settings.
   * **Edit Public Datasets**: Allows the user to modify (append or overwrite) custom datasets set to **Public**, even if they are not the owner.

**Step 2: Manage sharing for a specific dataset**

Once a dataset exists in the **Dataset Management** page, the **Owner** (or an authorized Editor) defines who can see or edit it.

1. Select **Settings** → **Configurations** → **Data Management** → **Dataset Management**.
2. Locate the dataset in the **Datasets** or **Dataset Views** table.
3. Right-click the dataset and select **Share**.
4. (If sharing is enabled) Search for the **User** or **User Group**.
5. Assign the access level: **Viewer** (read/query) or **Editor** (modify/append).
6. Set the **General access** state:
   * **Restricted**: Private to the Owner and explicitly added principals.
   * **Public**: Visible to all users with the **Dataset Management** component enabled.
7. Click **Save**.
