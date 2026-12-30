# Manage user roles

Path: Cortex Cloud Runtime Security > Onboard and Configure > Post-deployment steps > Manage user roles and access management > Manage user roles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Manage Cortex Cloud user roles and define permissions for tenant access.

> **Warning:** ### Prerequisite
>
> **Warning:** Managing user roles in Cortex Cloud Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see _Predefined user roles_ in [Set up users, groups, and roles](../../deployment-steps-and-checklist/set-up-users-and-roles.md).

Review the following topics:

* Set up users and roles
* User group management
* Assign user roles and groups
* Manage user roles and access management

Manage user roles that are assigned to Cortex Cloud users, user groups, or API keys. User roles enable you to define the type of access and actions a user can perform.

You can only set dataset access permissions from a user role in Cortex Cloud **Access Management** for the tenant. When creating user roles from the Cortex Gateway, these settings are disabled. By default, dataset access management is disabled, and users have access to all system datasets; existing custom roles keep the settings previously saved for them. If you enable dataset access management, you must configure access permissions for each user role based on the dataset type:

* **System-managed datasets**: (Raw, System, Snapshot, and External) Configure access permissions using RBAC for each dataset under **Datasets**.
* **User-managed datasets**: (User, Lookup, Dataset Views, and Correlation) Configure access using the **Dataset Management** page (under **Configurations** → **Data Management**) and per-object sharing.

When a dataset component is enabled for a particular role, the Issues and Cases pages include information about datasets.

**Create a user role**

1. Select **Settings** → **Configurations** → **Access Management** → **Roles**.
2. Click **New Role**.
3. Under **Role Name**, enter a name for the user role.
4. (Optional) Under **Description**, enter a description for the user role.
5. Under **Components**, expand each list and select the permissions for each of the components.
6. Under **Datasets (Disabled)**, you have two options for setting the Cortex Query Language (XQL) dataset access permissions for the user role:
   * Set the user role with access to all XQL datasets by leaving the dataset access management as disabled (default).
   *   Set the user role with limited access to certain XQL datasets by selecting the **Enable dataset access management** toggle and selecting the datasets under the different dataset category headings.

       &gt; **Note:**
&gt; NoteOnly system-managed datasets are listed here. User-managed datasets (User, Lookup, Dataset Views, and Correlation) are managed through the **Dataset Management** page and per-object sharing.

7. Click **Save**.

**Edit a user role**

1. Select **Settings** → **Configurations** → **Access Management** → **Roles**.
2. Right-click the relevant user role, and select **Edit Role**.
3. (Optional) Under **Role Name**, modify the name for the user role.
4. (Optional) Under **Description**, enter a description for the user role or modify the current description.
5. Under **Components**, expand each list and select the permissions for each of the components.
6. Under **Datasets**, you have two options for setting the Cortex Query Language (XQL) dataset access permissions for the user role:
   * Set the user role with access to all XQL datasets by disabling the **Enable dataset access management** toggle.
   *   Set the user role with limited access to certain XQL datasets by selecting the **Enable dataset access management** toggle and selecting the datasets under the different dataset category headings.

       &gt; **Note:**
&gt; NoteOnly system-managed datasets are listed here. User-managed datasets (User, Lookup, Dataset Views, and Correlation) are managed through the **Dataset Management** page and per-object sharing.

7. Click **Save**.

**Create new role based on an existing role**

1. Select **Settings** → **Configurations** → **Access Management** → **Roles**.
2. Right-click the relevant user role, and select **Save As New Role**.
3. (Optional) Under **Role Name**, modify the name for the user role.
4. (Optional) Under **Description**, enter a description for the user role or modify the current description.
5. Under **Components**, expand each list and select the permissions for each of the components.
6. Under **Datasets**, you have two options for setting the Cortex Query Language (XQL) dataset access permissions for the user role:
   * Set the user role with access to all XQL datasets by disabling the **Enable dataset access management** toggle.
   *   Set the user role with limited access to certain XQL datasets by selecting the **Enable dataset access management** toggle and selecting the datasets under the different dataset category headings.

       &gt; **Note:**
&gt; NoteOnly system-managed datasets are listed here. User-managed datasets (User, Lookup, Dataset Views, and Correlation) are managed through the **Dataset Management** page and per-object sharing.

7. Click **Save**.
