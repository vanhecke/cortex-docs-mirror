# Microsoft Azure outpost permissions
> List of Microsoft Azure provider outpost permissions for Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions

When onboarding Microsoft Azure outposts, Cortex creates an authentication template that requests the permissions needed for monitoring your cloud environment. Depending on which security capabilities you select in the onboarding wizard, different permissions are requested.

The permissions are organized by security module. Each module page lists its roles, and each role page lists the CSP permissions being requested as well as the purpose (and where relevant, the scope).

**Note:**
**Note:** If you [bring your own app registration](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa.md), the principal named **Outpost app registration SP** in the permission tables is the service principal of your own app registration, and **Outpost app registration (application)** is your own app registration. If you also bring your own scanner managed identities, the managed identity principals are your own identities. Cortex assigns the same permissions in either case, except the Microsoft Graph `Application.Read.All` permission, which does not apply when you bring your own app registration.

See the roles and permissions for each module:

* [Required base permissions](microsoft-azure-outpost-permissions/required-base-permissions.md)
* [ADS permissions](microsoft-azure-outpost-permissions/ads.md)
* [DSPM permissions](microsoft-azure-outpost-permissions/dspm.md)
* [Registry permissions](microsoft-azure-outpost-permissions/registry.md)
* [Serverless permissions](microsoft-azure-outpost-permissions/serverless.md)
* [Proxy permissions](microsoft-azure-outpost-permissions/proxy.md)
* [Graph Application Integration permissions](microsoft-azure-outpost-permissions/graph-application-integration.md)
