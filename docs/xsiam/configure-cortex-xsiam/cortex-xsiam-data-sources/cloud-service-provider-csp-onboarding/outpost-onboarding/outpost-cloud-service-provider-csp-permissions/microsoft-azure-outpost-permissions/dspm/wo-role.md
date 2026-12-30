# wo-role

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Outpost Cloud Service Provider (CSP) permissions > Microsoft Azure outpost permissions > DSPM permissions > wo-role
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/wo-role
Products: cortex-xsiam
Summary: Review the Microsoft Azure outpost permissions that Cortex XSIAM requests for the wo-role role in the DSPM module.
The following Azure permissions are granted by the `wo-role` role.

| Permission | Assigned To (Component) | Applies To (Scope) | Principal (Identity) | Description |
| --- | --- | --- | --- | --- |
| `Microsoft.Compute/disks/delete` | `cortex-<resources_sufix>` (Resource Group) | Resource group | Outpost app registration SP | Delete disks after scanning has finished. Critical for remediation and resource hygiene, preventing data exfiltration and reducing the attack surface; ensures temporary disks used during analysis do not remain as dangling resources. |
| `Microsoft.Compute/disks/read` | `cortex-<resources_sufix>` (Resource Group) | Resource group | Outpost app registration SP | Retrieve disk metadata. Used to identify disk properties and states, such as detecting dangling disks, ensuring accurate inventory and assessment of storage resources within the environment. |
| `Microsoft.Compute/disks/write` | `cortex-<resources_sufix>` (Resource Group) | Resource group | Outpost app registration SP | Create a disk from a snapshot before attaching it to a workload. Essential for dynamic scanning and analysis without affecting the live environment; allows creation of a temporary disk copy to be analyzed securely by the scanner. |
