# Graph Application Integration permissions
> Review the Microsoft Azure permissions that Cortex uses for the Microsoft Graph Application integration, organized by role.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/graph-application-integration

Graph Application Integration permissions let Cortex discover the applications that are registered in your Azure tenant and assess their risk.

The following table lists the roles that the Microsoft Graph Application integration uses:

| Role or policy | Description | Created |
|---|---|---|
| [Microsoft Graph application permission (Application.Read.All)](graph-application-integration/microsoft-graph-application-permission.md) | Lets Cortex read the application registrations in your tenant. Read-only. Takes effect only after an administrator of the tenant grants consent. | For every outpost, unless you bring your own app registration |
