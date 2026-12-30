# Reference H: Permissions

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > Branch periodic scans > References > Reference H: Permissions
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/branch-periodic-scans/references/reference-h-permissions
Products: cortex-cloud, appsec
Summary: Permissions required to view and rescan branch periodic scans.
| Permission | Scope |
| --- | --- |
| **Application Security Periodic `View`** | View branch periodic scan results. |
| **Application Security Periodic `View/Edit`** | Trigger a rescan on a branch periodic scan. |
| **Application Security PR Scans `View`** | View pull request scan results. |
| **Application Security CI CD Scans `View`** | View CI scan results. |

A user holding **Application Security Periodic `View`** without **Application Security Periodic `View/Edit`** can read every scan result and cannot trigger a rescan. When the **Rescan** control is unavailable on a scan with a health value of **Error** or **Partially** (completed), the cause is the missing edit permission.
