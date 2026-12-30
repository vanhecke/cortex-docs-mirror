---
description: List of Microsoft Azure provider outpost permissions for Cortex Data Security.
tags:
  - cortex-data-security
---

# Microsoft Azure outpost permissions

When onboarding Microsoft Azure outposts, Cortex Data Security creates an authentication template that requests the permissions needed for monitoring your cloud environment. Depending on which security capabilities you select in the onboarding wizard, different permissions are requested.

The permissions are organized by security module. Each module page lists its roles, and each role page lists the CSP permissions being requested as well as the purpose (and where relevant, the scope).

{% hint style="info" %}
**Note:** If you [bring your own app registration](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa), the principal named **Outpost app registration SP** in the permission tables is the service principal of your own app registration, and **Outpost app registration (application)** is your own app registration. If you also bring your own scanner managed identities, the managed identity principals are your own identities. Cortex Data Security assigns the same permissions in either case, except the Microsoft Graph `Application.Read.All` permission, which does not apply when you bring your own app registration.
{% endhint %}

See the roles and permissions for each module:

* [Required base permissions](microsoft-azure-outpost-permissions/required-base-permissions)
* [ADS permissions](microsoft-azure-outpost-permissions/ads)
* [DSPM permissions](microsoft-azure-outpost-permissions/dspm)
* [Registry permissions](microsoft-azure-outpost-permissions/registry)
* [Serverless permissions](microsoft-azure-outpost-permissions/serverless)
* [Proxy permissions](microsoft-azure-outpost-permissions/proxy)
* [Graph Application Integration permissions](microsoft-azure-outpost-permissions/graph-application-integration)
