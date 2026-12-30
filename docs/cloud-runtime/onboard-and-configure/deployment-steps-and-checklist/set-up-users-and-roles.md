# Set up users, groups, and roles

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Set up users, groups, and roles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/set-up-users-and-roles
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn how to set up users and roles in Cortex Cloud.
Cortex Cloud uses both Role-Based Access Control (RBAC) and Scope-Based Access Control (SBAC) to manage roles with specific permissions for controlling user access.

RBAC helps manage access to Cortex Cloud components and Cortex Query Language (XQL) datasets, so that users, based on their roles, are granted minimal access required to accomplish their tasks.

SBAC refines the RBAC permissions by granting access only to the relevant data that the user requires for their designated role. Users with **Access Management** permission can apply scopes to limit the data and content that users can be granted access to in Cortex Cloud, which are divided into different scoping areas. The scoping areas include Assets, Cases and Issues, and Endpoints, which can be applied as relevant to the enforcement area or entity. For more information on user scopes, see [Manage user scope](../post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

Cortex Gateway and the tenant have different options and requirements.

**Cortex Gateway**
- Details: A centralized portal for managing roles, user groups, and users for all tenants. Any roles and user groups created in Cortex Gateway are available for all tenants.
In **Cortex Gateway**, on the **Permissions** page, you can manage users that have been added to your Customer Support Portal account or view users that have been created in the tenant using SSO (you cannot edit SSO users in Cortex Gateway). All users must have at least one role or belong to at least one user group to be saved in the Cortex Gateway. You can exclude different tenants or different Cortex products. For more information, see Cortex Gateway Administrator Guide.
> **Note:**
> To make users visible in the **Users** list within the Cortex tenant, an administrator must first assign them the **Cortex User** role in the Customer Support Portal (CSP). For more information, see [Manage user roles](../post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles.md).
Only users with the Account Admin role can manage roles, tenants, and user groups in Cortex Gateway.
 |
| Cortex Cloud tenant | (Recommended) All permissions and roles are specific to the tenant and exist only at the tenant level. Advanced settings, such as SBAC and Dataset access management, can be defined at the tenant level.
Managing users, roles, scopes, user groups, and authentication settings in Cortex Cloud requires **View/Edit** RBAC permissions for **Access Management** (under **Configurations**). Account Admin and Instance Administrator roles are granted this permission by default.
For more information, see [Manage user roles](../post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles.md).
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |


## Parts

- [Part 2](set-up-users-and-roles--02-predefined-user-roles.md)
- [Part 3](set-up-users-and-roles--03-part-3.md)
- [Part 4](set-up-users-and-roles--04-assign-user-roles-and-groups.md)
