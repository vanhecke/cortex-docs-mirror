# Microsoft Azure outpost permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Outpost Cloud Service Provider (CSP) permissions > Microsoft Azure outpost permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: List of Microsoft Azure provider outpost permissions for Cortex XSIAM.

When onboarding Microsoft Azure outposts, Cortex XSIAM creates an authentication template that requests the permissions needed for monitoring your cloud environment. Depending on which security capabilities you select in the onboarding wizard, different permissions are requested.

The permissions are organized by security module. Each module page lists its roles, and each role page lists the CSP permissions being requested as well as the purpose (and where relevant, the scope).

> **Note:** **Note:** If you [bring your own app registration](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa.md), the principal named **Outpost app registration SP** in the permission tables is the service principal of your own app registration, and **Outpost app registration (application)** is your own app registration. If you also bring your own scanner managed identities, the managed identity principals are your own identities. Cortex XSIAM assigns the same permissions in either case, except the Microsoft Graph `Application.Read.All` permission, which does not apply when you bring your own app registration.

See the roles and permissions for each module:

* [Required base permissions](microsoft-azure-outpost-permissions/required-base-permissions.md)
* [ADS permissions](microsoft-azure-outpost-permissions/ads.md)
* [DSPM permissions](microsoft-azure-outpost-permissions/dspm.md)
* [Registry permissions](microsoft-azure-outpost-permissions/registry.md)
* [Serverless permissions](microsoft-azure-outpost-permissions/serverless.md)
* [Proxy permissions](microsoft-azure-outpost-permissions/proxy.md)
* [Graph Application Integration permissions](microsoft-azure-outpost-permissions/graph-application-integration.md)
