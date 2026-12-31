# Cortex service ID (cortex-{suffix}-service-id)
> Review the IBM Cloud permissions that Cortex requests for the Cortex service ID (cortex-{suffix}-service-id) in the Base (including Discovery Engine) capability.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortex-cloud-service-id-cortex-suffix-service-id, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortex-cloud-service-id-cortex-suffix-service-id

This IBM Cloud service ID is the identity that Cortex authenticates as. Cortex uses an API key for the service ID, which it stores encrypted. The service ID has only Viewer and Reader roles and read-only custom roles. It has no permission to create, change, or delete your resources.

Created when: Account onboarding only.
Assigned to: Cortex, through the service ID API key that you provide when you manually connect the cloud instance.
Assignment scope: IBM Cloud account.
Used by: Cortex asset discovery to read resource and account configuration.
Regional scope: All supported IBM Cloud regions for resource discovery. Global for account-level resources.
Resources created: Service ID, API key (`cortex-{suffix}-api-key`, plus `cortex-{suffix}-api-key-2` after the first rotation), custom roles, access policies, and user tags on the service ID.
