# Network Scanners permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Configuration permissions > Network Scanners permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/network-scanners-permissions
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM network scanner configuration and operations.
Located under Settings → Configurations → Network Scanning, this permission allows administrators to set up scan definitions, manage credentials for authenticated scans, configure targets, and view results.

Requires either the ASM and the Exposure Management add-ons, or a Cortex XSIAM Premium license with the Exposure Management add-on.

For more information, see [Cortex Network Scanner](../../../detect-investigate-and-respond-to-threats/exposure-management/cortex-network-scanner.md).

While configured under Integrations, Network Scanners serve as the active discovery engine for the broader vulnerability lifecycle. Data generated here directly populates the Vulnerability Management and Exposure Management modules.

- None: Users cannot access the Network Scanners page. — SOC Tier-1 and 2 Analysts: No scanning responsibilities.
- View: SOC Tier-3 Analyst: Review scan configurations.
- View: Threat Hunter: Review scan data.
- View/Edit: Full control to create, configure, run, and delete network scan configurations — Security Engineer: Configure vulnerability scanning.

#### Required and recommended permissions

Vulnerability scanning is deeply integrated with asset discovery and infrastructure. Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Vulnerability Testing (under Attack Surface) | View or View/Edit | Core permission to access Network Scanners pages. Required. |
| Credentials | View/Edit | Strongly recommended to manage scan authentication credentials used for authenticated vulnerability scanning. |
| Broker Service | View/Edit | Required if using Broker VM as the scanning infrastructure. |
| Cases & Issues | View | Recommended to view vulnerability-related cases and issues generated from scan results. |
| Query Center | View | Recommended to query scan results and vulnerability data via XQL. |
