# Device Control

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Inventory - Agent permissions > Device Control
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/inventory-agent-permissions/device-control
Products: cortex-xdr
Summary: Configure permissions for device control.
Manage policies for external devices connected to endpoints. Controls access permissions for USB drives, Bluetooth devices, and other peripherals. For more information, see [Device control](../../../protect-your-endpoints/install-and-manage-endpoints/harden-endpoint-security/device-control.md).

> **Warning:** ### Caution
>
> **Warning:** Device Control is critical for data loss prevention. Overly restrictive policies may impact productivity, while permissive policies may enable data exfiltration. Balance security requirements with operational needs.

- None: Device Control Violations
- None: Disk Encryption Visibility
- None: Under Policy Management:
- Device Permanent/Temporary Exceptions
- Settings: Device Management
- Extensions: Policy Rules
- Extensions: Profiles
- None: Device Permanent/Temporary Exceptions
- None: Settings: Device Management
- None: Extensions: Policy Rules
- None: Extensions: Profiles
- View: SOC- Tier 2 Analyst: Understanding device control helps investigate data exfiltration or unauthorized device usage. Critical for insider threat investigations
- View: SOC Tier-3 Analyst: View, but may need view/edit for emergency containment of data exfiltration (blocking all USB devices), but should require approval
- View: Threat Hunter: Device control visibility helps understand potential data exfiltration vectors. Hunters need to know what devices are allowed.
- View/Edit: All view capabilities, plus managing policies and exceptions. Additional action permissions with View/Edit permissions, such as Device Control Rules and Device Control Exceptions. — Security Engineer: Responsible for device control rule development and maintenance. Creates and optimizes device policies.

**Device Control sub-permissions**

- Device Control Rules: Checked: Users can create, edit, delete, and enable/disable device control rules (**Inventory** → **Endpoints** → **Policy Management** → **Extensions** → **Policy Rules**).
- Device Control Rules: Unchecked: Rule actions are disabled within profiles.
- Device Control Exceptions: Create exceptions to device control rules for specific devices or users.
Users can create, edit, and delete permanent or temporary exceptions that override device control rules (**Inventory** → **Endpoints** → **Policy Management** → **Extensions** → **Device Permanent Exceptions**, or **Device Temporary Execptions**).
> **Note:**
> Exceptions bypass device control rules and can create security gaps. Implement approval workflows and regular exception reviews. Consider requiring business justification for all exceptions.
- Checked: Users can add device exceptions.
- Unchecked: The Add Exception action is disabled.
> **Note:**
> Consider adding Device Control Rules. Understanding existing rules is essential before creating exceptions. Exceptions should be targeted to specific rules to minimize security impact.
 | Security Engineer: Responsible for exception management with proper documentation. Creates exceptions based on approved business requests with appropriate scope and expiration. |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reasons |
| --- | --- | --- |
| Agent Groups | View | Required. Must understand group structure to target device control rules and policies correctly. Incorrect targeting can block legitimate devices or allow unauthorized ones. |
| Agent Extension Policies | View | Strongly Recommended. Device Control rules and profiles are managed through extension policies. An extension policy context is needed to understand the full device control configuration. |
| Agent Administrations | View | Strongly Recommended. View endpoints to correlate device violations with endpoint data and understand which endpoints are generating events. |
| Cases & Issues | View | Strongly Recommended. Review device-related security events to inform policy decisions. Understanding data exfiltration attempts helps create effective rules and policies. |
| Host Insights | View | Recommended. View detailed endpoint device information, including connected devices, USB history, and compliance status. |
