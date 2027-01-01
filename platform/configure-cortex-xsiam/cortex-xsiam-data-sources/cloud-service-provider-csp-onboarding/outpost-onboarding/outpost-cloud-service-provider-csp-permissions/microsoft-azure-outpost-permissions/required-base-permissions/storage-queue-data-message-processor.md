# Storage Queue Data Message Processor (Built-in role)
> Review the Microsoft Azure role that lets Cortex read messages about new scan data in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-queue-data-message-processor, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-queue-data-message-processor, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-queue-data-message-processor, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-queue-data-message-processor, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-queue-data-message-processor

Microsoft built-in role that lets Cortex read and process messages in the outpost's communication queues. The messages tell Cortex that new scan data is available.

Created: For every outpost.
Assigned to: The service principal of the outpost app registration.
Assignment scope: Outpost resource group only. The role can read and process messages only in the communication queues.
Used by: Cortex, to find out when scan data is ready.

**Storage Queue Data Message Processor permissions:**

| Permission | Purpose |
|---|---|
| **Storage Queue Data Message Processor** (built-in) | Built-in role granting read/process access to Storage Queue messages used for outpost event processing. Conditioned to queues matching `*bc-sq*`. |
