# Main outpost role ({resource-group-name}-cortex-role)
> Review the Microsoft Azure permissions that Cortex uses to manage the temporary disks for DSPM scans in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/wo-role, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/wo-role

Custom Azure RBAC role that lets Cortex create, read, and delete the temporary disks that DSPM scans. This page lists only the permissions that DSPM uses.

Created: For every outpost.
Assigned to: The service principal of the outpost app registration.
Assignment scope: Outpost resource group. If **Outpost networking** is set to **Custom**, also your virtual network.
Used by: Cortex, to manage the temporary disks for DSPM scans.

**`{resource-group-name}-cortex-role` permissions:**

| Permission | Purpose |
|---|---|
| `Microsoft.Compute/disks/delete` | Delete disks after scanning has finished. Critical for remediation and resource hygiene, preventing data exfiltration and reducing the attack surface; ensures temporary disks used during analysis do not remain as dangling resources. |
| `Microsoft.Compute/disks/read` | Retrieve disk metadata. Used to identify disk properties and states, such as detecting dangling disks, ensuring accurate inventory and assessment of storage resources within the environment. |
| `Microsoft.Compute/disks/write` | Create a disk from a snapshot before attaching it to a workload. Essential for dynamic scanning and analysis without affecting the live environment; allows creation of a temporary disk copy to be analyzed securely by the scanner. |
