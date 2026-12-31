# Registry scan permissions
> Review the Oracle Cloud Infrastructure (OCI) Registry scan permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/registry-scan, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/registry-scan

Registry scanning permissions for OCI consist of policy statements for the registry scanning dynamic group, plus base permissions that registry scanning inherits.

The following table lists the permission sets for Registry scan:

| Permission set | Description |
|---|---|
| [Dynamic group permissions](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/registry-scan/dynamic-group-permissions.md) | These policy statements grant the `registry-scan` dynamic group the access that registry scanning needs in your OCI tenancy. |
| [Inherited base permissions for registry scanning](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/registry-scan/inherited-base-permissions-for-registry-scanning.md) | These policy statements are base permissions that registry scanning inherits in your OCI tenancy. |
