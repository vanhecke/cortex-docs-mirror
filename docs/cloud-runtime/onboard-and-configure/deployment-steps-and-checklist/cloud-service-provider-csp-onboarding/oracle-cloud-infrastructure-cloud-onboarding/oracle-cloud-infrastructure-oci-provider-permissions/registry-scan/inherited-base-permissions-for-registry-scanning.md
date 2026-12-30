# Inherited base permissions for registry scanning

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Oracle Cloud Infrastructure cloud onboarding > Oracle Cloud Infrastructure (OCI) provider permissions > Registry Scan permissions > Inherited base permissions for registry scanning
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/registry-scan/inherited-base-permissions-for-registry-scanning
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/registry-scan/inherited-base-permissions-for-registry-scanning
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/registry-scan/inherited-base-permissions-for-registry-scanning
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Oracle Cloud Infrastructure (OCI) permissions that Cortex Cloud requests for the Inherited base permissions for registry scanning in the Registry Scan capability.

These policy statements are base permissions that registry scanning inherits in your OCI tenancy. The following table lists each statement, its scope, and its purpose:

| Permission | Scope | Purpose |
| --- | --- | --- |
| Allow any-user to manage buckets in tenancy | Tag-scoped (project_id) | Create/manage buckets for scan data |
| Allow any-user to manage objects in tenancy | Tag-scoped (project_id) | Read/write objects (artifacts, logs, results) |
| Allow any-user to use keys in tenancy | Tag-scoped (project_id) | Decrypt secrets for registry access |
| Allow any-user to manage secret-versions in tenancy | Tag-scoped (project_id) | Rotate credentials and manage secret versions |
| Allow any-user to manage secrets in tenancy | Tag-scoped (project_id) | Create/update secrets for scanners |
| Allow any-user to manage secret-family in tenancy | Tag-scoped (project_id) | Broader secret-management rights |
| Allow any-user to manage vaults in tenancy | Tag-scoped (project_id) | Create/administer Vaults for key and secret storage |
| Allow any-user to inspect tag-family in tenancy | Global | Discover tag namespaces/definitions |
| Allow any-user to use tag-family (namespace=cortex_cloud, managed_by=PANW) | Restricted | Restrict tag usage to Palo Alto-managed groups |
| Endorse any-group to use tag-namespaces in any-tenancy | Cross-tenancy | Allow tag namespace usage across tenancies |
