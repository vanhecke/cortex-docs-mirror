# Predefined roles in Cortex Gateway

Path: Cortex Gateway > Roles management > Predefined roles in Cortex Gateway
Source: https://cortex-docs.paloaltonetworks.com/gateway-guide/roles-management/predefined-roles-in-cortex-gateway
Products: cortex-xsiam, cortex-xdr, cortex-xdr-3, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix, cortex-data-security, cortex-xsoar-8-saas, cortex-xsoar-8-on-prem, cortex-xpanse
Summary: Review the predefined roles in the Cortex Gateway.
Part: 3 of 3
| Default Role | Description |
| --- | --- |
| Account Admin | A Super User role that is assigned directly to the user in Cortex Gateway and has full access to all Cortex products in your account, including all tenants added in the future. The Account Admin can assign roles for Cortex instances and activate Cortex tenants specific to the product. |
&gt; **Note:**
&gt; The user who activated the Cortex product is assigned the Account Admin role. You cannot create additional Account Admin roles in the Cortex tenant. If you do not want the user to have Account Admin permission, you need to remove the Account Admin role in Cortex Gateway.
 |
| Instance Administrator | View and edit permissions for all components and access all pages in the tenant. The Instance Administrator can also make other users an Instance Administrator for the tenant. If the tenant has predefined or custom roles, the Instance Administrator can assign those roles to other users.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Viewer                 | View the majority of the features for this instance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Developer              | Have limited permissions primarily focused on viewing and monitoring security information. Access and analyze scan results, track progress, and collaborate with security teams. Does not include ability to modify detection rules, enforcements, or directly address security issues.                                                                                                                                                                                                                                                                                                                                                                                                                         |
| CLI Read Only Role     | View scripts, playbooks, credentials, and CLI tool.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| CLI Role               | View scripts, playbooks, and credentials. View and edit permission for CLI tool.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| AppSec Admin           | Full permissions for all Cloud Application Security related activities. Create and modify detection rules within the Code/Build domain, track progress, and adjust enforcements as needed. Additionally, triage and investigate findings, issues, and cases spanning from code to cloud. The role also includes complete visibility into all cloud assets.                                                                                                                                                                                                                                                                                                                                                      |
| Security Admin         | Can triage and investigate issues and cases, respond (excluding Live Terminal), and edit profiles and policies.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

**Pre-defined roles for Cortex AgentiX**

Cortex AgentiX includes several out-of-the-box roles, such as:

**Account Admin**
- Type: Predefined
- Description: A super user role that is assigned directly to the user in Cortex Gateway or tenant and has full access to all Cortex products in your account, including all tenants added in the future. In Cortex Gateway, the Account Admin can assign roles for Cortex instances, and can also activate Cortex tenants specific to the product. This user has the same view/edit permissions in the tenant as the Instance Administrator.
&gt; **Note:**
&gt; The user who activated Cortex AgentiX is assigned the Account Admin role.
&gt; You can add the role to a user in Cortex Gateway or the tenant. You can only remove the Account Admin role from a user in Cortex Gateway.
&gt; Only users with the Account Admin role can add or remove another Account Admin user role.
You cannot edit this role. You can copy the role by saving it as a new role and then changing permissions.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Instance Administrator | Predefined | View/edit permissions for all components and access to all pages in the Cortex tenant. The Instance Administrator can also assign the Instance Administrator role to other users on the tenant. If the application has predefined or custom roles, the Instance Administrator can assign those roles to other users.
You cannot edit this role. You can copy the role by saving it as a new role and then changing permissions.

|
| Viewer                 | Predefined | Read permissions for all components and pages in the Cortex tenant.
Cortex AgentiX products comes out-of-the-box with the following Viewer roles:
- Viewer role created in Cortex Gateway. This role applies to all tenants. In the Cortex AgentiX tenant, you cannot edit this role, apart from changing advanced settings such as default dashboards. In Cortex Gateway, you can change permissions, apart from advanced settings. You can also delete the role (if not assigned to a user).
- Viewer role created in the tenant. This role is specific to the tenant. You can edit all permissions and delete the role (if not assigned to a user) in the tenant.

 |

&gt; **Note:** By default, users do not have roles assigned. If no direct or user group role has been assigned, users don't have permission to view or edit data in the Cortex tenant.

**Role-based permission levels for Cortex XPANSE**

**Predefined User Roles for Cortex Xpanse**

Cortex Xpanse provides a set of predefined user roles that you can use to assign View and Edit permission to Cortex Xpanse users. Each predefined role extends a specific set of privileges to users. The permissions defined in the predefined roles cannot be changed, but you can save a predefined role as a new role and edit it as needed.

The following tables describe the permissions defined for each of the predefined roles.

[Account Admin](#UUID-a460cba2-7f04-24a2-ded5-6f41013d8f7c_section-idm143400150018128_body)

The following table shows the permissions for the predefined role **Account Admin**.

| Section | Component | Permissions |  |  |
| --- | --- | --- | --- | --- |
|  |  | **None** | **View** | **View/Edit** |
| **Dashboards &amp; Reports** | Dashboards | - | - | [image: checkmark-n.png] |
|  | Reports | - | - | [image: checkmark-n.png] |
| **Incident Response** | Alerts &amp; Incidents | - | - | [image: checkmark-n.png] |
|  | Query Center | - | - | [image: checkmark-n.png] |
|  | Personal Query Library | - | - | [image: checkmark-n.png] |
|  | Playbooks | - | - | [image: checkmark-n.png] |
|  | Remediation Path Rules | - | - | [image: checkmark-n.png] |
|  | Attack Surface Rules | - | - | [image: checkmark-n.png] |
| **Assets** | Network Configuration | - | - | [image: checkmark-n.png] |
|  | Asset Inventory | - | - | [image: checkmark-n.png] |
|  | Business Unit Overrides | - | - | [image: checkmark-n.png] |
|  | Websites | - | [image: checkmark-n.png] | - |
| **Marketplace** | Browse | - | - | [image: checkmark-n.png] |
| **Configurations** | Auditing | - | [image: checkmark-n.png] | - |
|  | General Configuration | - | -- | [image: checkmark-n.png] |
|  | Alert Notifications | - | - | [image: checkmark-n.png] |
|  | Integrations | - | - | [image: checkmark-n.png] |
|  | Public API | - | - | [image: checkmark-n.png] |

[Instance Admin](#UUID-a460cba2-7f04-24a2-ded5-6f41013d8f7c_section-idm452718510969763327740572223_body)

The following table shows the permissions for the predefined role **Instance Admin**.

****
- Component: 
- Permissions: **None**
- : **View**
- : **View/Edit**

****Dashboards &amp; Reports****
- Component: Dashboards
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Reports
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Incident Response****
- Component: Incidents and Alerts
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Query Center
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: Personal Query Library
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: Playbooks
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Detection and Threat Intel****
- Component: Attack Surface Rules
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Assets****
- Component: Network Configuration
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: Compliance
- Permissions: [image: checkmark-n.png]
- : -
- : -

****Assets****
- Component: Websites
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Asset Inventory
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Marketplace****
- Component: Browse
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Settings****
- Component: Auditing
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: General Configuration
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Alert Notifications
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Integrations
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Public API
- Permissions: -
- : -
- : [image: checkmark-n.png]

[Analyst](#UUID-a460cba2-7f04-24a2-ded5-6f41013d8f7c_section-idm45220633476352333260203094_body)

The following table shows the permissions for the predefined role **Analyst**.

****
- Component: 
- Permissions: None
- : View
- : View/Edit

****Dashboards &amp; Reports****
- Component: Dashboards
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Reports
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Incident Response****
- Component: Incidents and Alerts
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Query Center
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Personal Query Library
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Detection and Threat Intel****
- Component: Attack Surface Rules
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Assets****
- Component: Websites
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Asset Inventory
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Marketplace****
- Component: Browse
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Settings****
- Component: Auditing
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: General Configuration
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: Alert Notifications
- Permissions: [image: checkmark-n.png]
- : -
- : 

****
- Component: Integrations
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Public API
- Permissions: -
- : [image: checkmark-n.png]
- : -

[Security Engineer](#UUID-a460cba2-7f04-24a2-ded5-6f41013d8f7c_section-idm4654583494377633326029782765_body)

The following table shows the permissions for the predefined role **Security Engineer**.

****
- Component: 
- Permissions: None
- : View
- : View/Edit

****Dashboards &amp; Reports****
- Component: Dashboards
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Reports
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Incident Response****
- Component: Incidents and Alerts
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Query Center
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Personal Query Library
- Permissions: -
- : -
- : [image: checkmark-n.png]

****
- Component: Playbooks
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Detection and Threat Intel****
- Component: Attack Surface Rules
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Assets****
- Component: Websites
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Asset Inventory
- Permissions: -
- : [image: checkmark-n.png]
- : -

****Marketplace****
- Component: Browse
- Permissions: -
- : [image: checkmark-n.png]
- : 

****Settings****
- Component: Auditing
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: General Configuration
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Alert Notifications
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: Integrations
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Public API
- Permissions: -
- : [image: checkmark-n.png]
- : -

[Privileged IT Admin](#UUID-a460cba2-7f04-24a2-ded5-6f41013d8f7c_section-idm4522063318030433326057430531_body)

The following table shows the permissions for the predefined role **Privileged IT Admin**.

| Section | Component | Permissions |  |  |
| --- | --- | --- | --- | --- |
|  |  | **None** | **View** | **View/Edit** |
| **Dashboards &amp; Reports** | Dashboards | [image: checkmark-n.png] | - | - |
|  | Reports | [image: checkmark-n.png] | - | - |
| **Incident Response** | Incidents and Alerts | [image: checkmark-n.png] | - | - |
|  | Query Center | [image: checkmark-n.png] | - | - |
|  | Personal Query Library | [image: checkmark-n.png] | - | - |
|  | Playbooks | - | - | [image: checkmark-n.png] |
| **Detection and Threat Intel** | Attack Surface Rules | [image: checkmark-n.png] | - | - |
| **Assets** | Websites | [image: checkmark-n.png] | - | - |
|  | Asset Inventory | [image: checkmark-n.png] | - | - |
| **Marketplace** | Browse | - | - | [image: checkmark-n.png] |
| **Settings** | Auditing | [image: checkmark-n.png] | - | - |
|  | General Configuration | - | - | [image: checkmark-n.png] |
|  | Alert Notifications | [image: checkmark-n.png] | - | - |
|  | Integrations | - | - | [image: checkmark-n.png] |
|  | Public API | - | - | [image: checkmark-n.png] |

[Viewer](#UUID-a460cba2-7f04-24a2-ded5-6f41013d8f7c_section-idm4659587477665633326065697214_body)

The following table shows the permissions for the predefined role **Viewer**.

****
- Component: 
- Permissions: **None**
- : **View**
- : **View/Edit**

****Dashboards &amp; Reports****
- Component: Dashboards
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Ingestion Monitoring
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: Reports
- Permissions: -
- : -
- : [image: checkmark-n.png]

****Incident Response****
- Component: Incidents and Alerts
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Query Center
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Personal Query Library
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Playbooks
- Permissions: -
- : [image: checkmark-n.png]
- : -

****Detection and Threat Intel****
- Component: Attack Surface Rules
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Threat Intel
- Permissions: [image: checkmark-n.png]
- : -
- : -

****
- Component: Asset Inventory
- Permissions: -
- : [image: checkmark-n.png]
- : -

****Marketplace****
- Component: Browse
- Permissions: -
- : [image: checkmark-n.png]
- : -

****Settings****
- Component: Auditing
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: General Configuration
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Alert Notifications
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Integrations
- Permissions: -
- : [image: checkmark-n.png]
- : -

****
- Component: Public API
- Permissions: -
- : [image: checkmark-n.png]
- : -
