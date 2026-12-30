# Cortex XSIAM service ID (cortex-{suffix}-service-id)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions > Base (including Discovery Engine) permissions > Cortex XSIAM service ID (cortex-{suffix}-service-id)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortex-xsiam-service-id-cortex-suffix-service-id
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortex-cloud-service-id-cortex-suffix-service-id
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortex-cloud-service-id-cortex-suffix-service-id
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortex-xdr-service-id-cortex-suffix-service-id
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud permissions that Cortex XSIAM requests for the Cortex XSIAM service ID (cortex-{suffix}-service-id) in the Base (including Discovery Engine) capability.

This IBM Cloud service ID is the identity that Cortex XSIAM authenticates as. Cortex XSIAM uses an API key for the service ID, which it stores encrypted. The service ID has only Viewer and Reader roles and read-only custom roles. It has no permission to create, change, or delete your resources.

|  |  |
| --- | --- |
| Created when | Account onboarding only. |
| Assigned to | Cortex XSIAM, through the service ID API key that you provide when you manually connect the cloud instance. |
| Assignment scope | IBM Cloud account. |
| Used by | Cortex XSIAM asset discovery to read resource and account configuration. |
| Regional scope | All supported IBM Cloud regions for resource discovery. Global for account-level resources. |
| Resources created | Service ID, API key (`cortex-{suffix}-api-key`, plus `cortex-{suffix}-api-key-2` after the first rotation), custom roles, access policies, and user tags on the service ID. |
