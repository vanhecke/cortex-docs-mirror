# Manage user roles
> Create and manage Cortex user roles with RBAC permissions, XQL dataset access controls, and scoped access settings.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: admin
src: cortex-xsiam/onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-roles, cortex-xdr/onboard-cortex-xdr/post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles, data-security-documentation/onboard-and-configure/post-onboarding/manage-user-roles-and-access-management/manage-user-roles

**Warning:**
### Prerequisite

[only XSIAM XDR]

Managing user roles in Cortex Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see _Predefined user roles_ in [Set up users and roles](../../deployment-steps/set-up-users-and-roles.md).

[/only]

[only CLOUD-PM CLOUD-RT]

Managing user roles in Cortex Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see _Predefined user roles_ in [Set up users, groups, and roles](../../../onboard-and-configure/deployment-steps-and-checklist/set-up-users-and-roles.md).

[/only]

[only DSPM]

Managing user roles in Cortex Data Security Access Management requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default. For more information, see Predefined user roles.

[/only]

Review the following topics:

[only XSIAM DSPM]

* [Set up users, groups, and roles](../../deployment-steps/set-up-users-and-roles.md)
* [User group management](../../deployment-steps/set-up-users-and-roles/user-group-management.md)
* [Assign user roles and groups](../../deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups.md)
* Manage user roles and access management

[/only]

[only XDR]

* [Set up users and roles](../../../onboard-cortex-xdr/deployment-steps/set-up-users-and-roles.md)
* [User group management](../../../onboard-cortex-xdr/deployment-steps/set-up-users-and-roles/user-group-management.md)
* [Assign user roles and groups](../../../onboard-cortex-xdr/deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups.md)
* Manage user roles and access management

[/only]

[only CLOUD-PM CLOUD-RT]

* Set up users and roles
* User group management
* Assign user roles and groups
* Manage user roles and access management

[/only]

Manage user roles that are assigned to Cortex users, user groups, or API keys. User roles enable you to define the type of access and actions a user can perform.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

You can only set dataset access permissions from a user role in Cortex **Access Management** for the tenant. When creating user roles from the Cortex Gateway, these settings are disabled. By default, dataset access management is disabled, and users have access to all system datasets; existing custom roles keep the settings previously saved for them. If you enable dataset access management, you must configure access permissions for each user role based on the dataset type:

[/only]

[only DSPM]

You can only set dataset access permissions from a user role in Cortex Data Security **Access Management** for the tenant. By default, dataset access management is disabled, and users have access to all system datasets; existing custom roles keep the settings previously saved for them. If you enable dataset access management, you must configure access permissions for each user role based on the dataset type:

[/only]

* **System-managed datasets**: (Raw, System, Snapshot, and External) Configure access permissions using RBAC for each dataset under **Datasets**.
* **User-managed datasets**: (User, Lookup, Dataset Views, and Correlation) Configure access using the **Dataset Management** page (under **Configurations** → **Data Management**) and per-object sharing.

When a dataset component is enabled for a particular role, the Issues and Cases pages include information about datasets.

[only XSIAM]

Be aware that even with scoped access to dataset rows applied, users can still indirectly access unauthorized dataset rows through dataset views and correlation rules. You can prevent this by ensuring that users don't have access to these dataset views and are unable to write correlation rules based on these datasets by managing per-object sharing and limiting role-level creation capabilities. For more information on row-level scoping, see [Manage user scope](manage-user-scope.md).

[/only]

**Create a user role**

1. Select **Settings** → **Configurations** → **Access Management** → **Roles**.
2. Click **New Role**.
3. Under **Role Name**, enter a name for the user role.
4. (Optional) Under **Description**, enter a description for the user role.
5. Under **Components**, expand each list and select the permissions for each of the components.
6. Under **Datasets (Disabled)**, you have two options for setting the Cortex Query Language (XQL) dataset access permissions for the user role:
   * Set the user role with access to all XQL datasets by leaving the dataset access management as disabled (default).
   *   Set the user role with limited access to certain XQL datasets by selecting the **Enable dataset access management** toggle and selecting the datasets under the different dataset category headings.

#### Note
Only system-managed datasets are listed here. User-managed datasets (User, Lookup, Dataset Views, and Correlation) are managed through the **Dataset Management** page and per-object sharing.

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

#### Note
Only system-managed datasets are listed here. User-managed datasets (User, Lookup, Dataset Views, and Correlation) are managed through the **Dataset Management** page and per-object sharing.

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

#### Note
Only system-managed datasets are listed here. User-managed datasets (User, Lookup, Dataset Views, and Correlation) are managed through the **Dataset Management** page and per-object sharing.

7. Click **Save**.
