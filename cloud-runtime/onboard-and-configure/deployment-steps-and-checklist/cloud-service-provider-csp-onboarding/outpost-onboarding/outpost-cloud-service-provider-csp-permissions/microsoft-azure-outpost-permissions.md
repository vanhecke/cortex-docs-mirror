---
description: >-
  Review the Microsoft Azure permissions that a Cortex Cloud outpost needs,
  organized by module and role.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Microsoft Azure outpost permissions

When you create an Azure outpost, the onboarding wizard generates a Terraform template. When you deploy it, the template creates the roles, role assignments, and managed identities that the outpost needs. You don't need to create or assign the permissions yourself. Review them to confirm that they meet your organization's security requirements.

{% hint style="info" %}
**Note:** If you [bring your own app registration](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa), the outpost app registration in the role pages is your own app registration. If you also bring your own scanner managed identities, the managed identities in the role pages are your own identities. Cortex Cloud assigns the same permissions in either case, except the Microsoft Graph `Application.Read.All` permission, which doesn't apply when you bring your own app registration.
{% endhint %}

## Azure outpost permissions by module

Each module page lists its roles, and each role page lists its permissions and their purpose. The following table lists the modules:

| Module                                                                                             | Description                                                                                                             |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [Required base permissions](microsoft-azure-outpost-permissions/required-base-permissions)         | Create, network, and delete the temporary scanner and proxy VMs, and exchange scan data with them.                      |
| [Agentless Disk Scanning (ADS)](microsoft-azure-outpost-permissions/ads)                           | Create, read, and delete the temporary disks that ADS scans, and store the scan results.                                |
| [Data Security Posture Management (DSPM)](microsoft-azure-outpost-permissions/dspm)                | Connect privately to the data stores that DSPM scans, and manage the temporary disks and credentials that a scan needs. |
| [Registry](microsoft-azure-outpost-permissions/registry)                                           | Read registry credentials, and store the results of container image scans.                                              |
| [Serverless](microsoft-azure-outpost-permissions/serverless)                                       | Store the results of serverless function scans.                                                                         |
| [Proxy](microsoft-azure-outpost-permissions/proxy)                                                 | Manage the public IP addresses of the proxy VM.                                                                         |
| [Graph Application Integration](microsoft-azure-outpost-permissions/graph-application-integration) | Read application registrations through Microsoft Graph.                                                                 |

## How Azure outpost permissions are assigned

Take the following into consideration when you review the permissions:

* Every outpost gets the permissions for all modules, whichever security capabilities you select. Only the **Outpost networking** option, proxy authentication, and bringing your own app registration or managed identities change the permissions.
* A role can appear in more than one module. Each module page lists only the permissions that the module uses.
* The role assignments cover only the outpost resource group. The exception is a custom network, where the main outpost role is also assigned on your virtual network.
