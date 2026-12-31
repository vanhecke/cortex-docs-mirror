# wo-role
> Review the Microsoft Azure outpost permissions that Cortex XSIAM requests for the wo-role role in the Proxy module.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/proxy/wo-role

[shared B0036]

| Permission | Assigned To (Component) | Applies To (Scope) | Principal (Identity) | Description |
|---|---|---|---|---|
| `Microsoft.Network/publicIPAddresses/delete` | `cortex-<resources_sufix>` (Resource Group) | Resource group | Outpost app registration SP | Delete unused public IP addresses. Critical for network security hygiene and cost management; cleans up temporary public IPs used by proxy VMs. |
| `Microsoft.Network/publicIPAddresses/join/action` | `cortex-<resources_sufix>` (Resource Group) | Resource group | Outpost app registration SP | Attach public IP addresses to the NIC of a proxy VM. Necessary for secure network configuration of the egress proxy. |
| `Microsoft.Network/publicIPAddresses/read` | `cortex-<resources_sufix>` (Resource Group) | Resource group | Outpost app registration SP | List existing static public IP addresses. Identifies available IPs that can be used by proxy VMs for egress traffic. |
| `Microsoft.Network/publicIPAddresses/write` | `cortex-<resources_sufix>` (Resource Group) | Resource group | Outpost app registration SP | Create or update public IP addresses. Provisions necessary public entry/exit points for the isolated environment's communication needs (proxy VMs). |
