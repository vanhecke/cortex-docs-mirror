# Microsoft Graph application permission (Application.Read.All)
> Review the Microsoft Graph permission that Cortex uses to discover applications in your Azure tenant.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration/microsoft-graph-application-permission, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration/microsoft-graph-application-permission, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration/microsoft-graph-application-permission, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration/microsoft-graph-application-permission, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration/microsoft-graph-application-permission

Microsoft Graph application permission that lets Cortex read the application registrations in the Azure tenant that you monitor. The template only requests the permission. It takes effect after an administrator of the tenant grants consent.

Created: For every outpost, unless you bring your own app registration.
Assigned to: The outpost app registration.
Assignment scope: The Azure tenant that you monitor, after admin consent.
Used by: Cortex, for the Microsoft Graph Application integration.

**Microsoft Graph application permissions:**

| Permission | Purpose |
|---|---|
| Microsoft Graph `Application.Read.All` | Microsoft Graph application permission enabling the "Microsoft Graph Application" integration for asset discovery and risk management. Requested at onboarding and activated during Admin Consent. |
